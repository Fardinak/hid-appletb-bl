# Design notes: the mainline driver as it stands

Findings from reviewing the v7.3 driver (`hid-appletb-bl.c`) and
`touchbar-backlight.md`, and from searching the upstream submission history,
December 2026. Read this before changing the driver's interface.

## Corrections to touchbar-backlight.md

Applied on 2026-12-16, after checking them against the Linux v7.3 source:

- **Report 1 really is sent from a zeroed copy.** usbhid reads reports at start
  only for a connected hiddev (`usbhid_init_reports`) or for hidinput's
  resolution multiplier. `HID_CONNECT_DRIVER` connects neither, and the driver
  never issues GET_REPORT.
- **The binding split is explicit.** Both `hid-apple` and `hid-appletb-bl` match
  `05ac:8102`, and each returns `-ENODEV` on the other's interface.
- **The hid_field_extract warning carries the bound driver's name, but HID core
  prints it.**

## Behavior a driver change must keep

- **`0x20 = 1` on every report 1 write.** It is the apply command.
- **The `full_on` / `PM_HINT_FULLON` / `PM_HINT_NORMAL` gating.** Any new report
  3 or report 4 write must also happen with the device at full power.
- **`BL_CORE_SUSPENDRESUME`, and writing off in `remove()`.**
- **The report 4 read-modify-write.** Fetch report 4 from the device
  (`hid_hw_raw_request(..., HID_FEATURE_REPORT, HID_REQ_GET_REPORT)`) and change
  only `0x41`. Sending the kernel's unfetched copy would zero the calibrated
  min/max and the curve, and the T2 persists what it receives.
- **The probe-time checks that the fields exist and share a report.** Extend
  them to reports 3 and 4.

Also watch for these:

- **Existing bug:** `brightness=-1` indexes `appletb_bl_brightness_map[-1]`,
  because only the upper bound is clamped.
- **systemd-backlight:** it saves and restores `brightness` per device. On a
  distribution where it is not masked, a saved `2` restored into a wider range
  lands near the minimum.

## Who owns report 1

Report 1 (11 bytes) holds the display state: `0x20` command, `0x21` state
(1 on, 3 dim, 4 off), `0x22` unknown, `0x23` read-only scale factor. It is the
only report the stock driver writes.

The hardware does not require the kernel to be the only writer. The driver
just assumes it is, and caches three things that an outside writer would get
out of sync:

- **The sysfs value.** There is no `get_brightness`, so `actual_brightness`
  returns the cached value.
- **The `full_on` power hint.** A userspace "on" while the kernel thinks the bar
  is off leaves the device under normal power management while it is lit.
- **The level that suspend/resume restores.**

The driver never caches reports 3 and 4.

## hidraw

`hid_hw_start(hdev, HID_CONNECT_DRIVER)` connects no HID consumers: no hidinput,
no hidraw, no hiddev. That is why interface 0 has no `/dev/hidrawN`.

hidraw is the character device that gives userspace raw report access without
detaching the kernel driver: `read()` for input reports, `write()` for output
reports, `HIDIOCGFEATURE`/`HIDIOCSFEATURE` for feature reports, and
`HIDIOCGRDESC` for the descriptor. hidapi-based tools use it: FIDO2 keys,
controller software, fwupd, OpenRGB/libratbag.

Interface 1 (keyboard backlight) has a hidraw node because `hid-apple` starts
every device with `HID_CONNECT_DEFAULT`. That is the whole driver's default, not
a decision about the backlight. It has the same desync risk through the LED
class, so "single owner" is not a rule the HID subsystem applies.

A smaller alternative to a new sysfs interface: connect with
`HID_CONNECT_DRIVER | HID_CONNECT_HIDRAW`, and let userspace handle reports 3
and 4 through hidraw with a udev permission rule. The risk a reviewer would
raise is that nothing would stop userspace from writing report 1 as well.

## Upstream history

No submission or review explains why the driver uses `HID_CONNECT_DRIVER` or
why it has three levels.

- The patch (Aug 2024, Kerem Karabay's code, posted by Aditya Garg) states only
  that it "adds a driver for the backlight of Apple Touch Bars on x86 Macs":
  <https://lkml.rescloud.iu.edu/2408.0/05699.html>
- The only substantive review, by Thomas Weißschuh on v3, is about style:
  `static`, a trailing comma, `backlight_is_blank()`, an unused include.
  <https://lkml.iu.edu/hypermail/linux/kernel/2408.1/03043.html>
- The Dec 2024 four-patch resubmission applies those fixes, with no design
  discussion: <https://lists.openwall.net/linux-kernel/2024/12/29/83>
- The 2023 attempt (`apple-ibridge`/`apple-touchbar`, Ronald Tschalär's earlier
  code): <https://lkml.iu.edu/hypermail/linux/kernel/2302.1/02825.html>
- These did not load and are unread: Andy Shevchenko's 2023 review
  (<https://lore.kernel.org/all/Y+jPG4%2FEkYt1otap@smile.fi.intel.com/t/>), and
  patchwork entries `7D70F1FE-…@live.com` and `868AA58D-…@live.com` (bot wall).

The three levels come from Tschalär's T1-era `apple-touchbar` driver, which
used `0x20`/`0x21` for off, dim (state 2 on T1) and on, to dim and blank the bar
when idle. Its header comment says the report "has been determined to allow for
controlling of the touch bar's brightness: off (though touches are still
reported), dimmed, and full brightness"
(<https://lkml.iu.edu/hypermail/linux/kernel/2302.1/02829.html>). That driver
also started with `HID_CONNECT_DRIVER` (plus `HID_CONNECT_HIDINPUT`), and
`hid-appletb-kbd` uses `HID_CONNECT_HIDINPUT` only. No Touch Bar driver in this
family has ever created a hidraw node.

lore.kernel.org and patchwork.kernel.org now put automated clients behind a bot
check, so the lore links above can only be opened in a browser.

## Why M-series has a continuous scale

The hardware is different. On M-series the Touch Bar is a MIPI DSI panel on the
SoC's display pipe. `drivers/gpu/drm/panel/panel-summit.c` registers a
`BACKLIGHT_RAW` device, reads `max_brightness` from the device tree's
`max-brightness` property, and writes the level with
`mipi_dsi_dcs_set_display_brightness()`. On T2 the T2 owns the panel, and Linux
only sees a reverse-engineered vendor HID interface.

Both M-series Touch Bar device trees set `max-brightness = <255>` on
`dfr_panel: panel@0`: `t8103-j293.dts` (M1) and `t8112-j493.dts` (M2). The
binding `apple,summit.yaml` lists `max-brightness` as required, adds no
range of its own (it references `leds/backlight/common.yaml`), and uses 255
in its example. So 255 is the DCS brightness level of that panel, a hardware
property passed through as-is. It is not a convention that the T2 driver needs
to copy. The driver does not set `props.scale`, and its initial brightness is 0
until userspace writes one.

## What brightness 0 should mean

Checked December 2026.

**The written ABI does not decide it.**
`Documentation/ABI/stable/sysfs-class-backlight` says only that `brightness`
"Values are between 0 and max_brightness". It has no `scale` entry. The way to
power off is `bl_power`, where 4 is `FB_BLANK_POWERDOWN`. `include/linux/backlight.h`:

- `backlight_get_brightness()` returns 0 when `backlight_is_blank()` is true,
  that is when `power != BACKLIGHT_POWER_ON`, or when the core state is
  `BL_CORE_SUSPENDED` or `BL_CORE_FBBLANK`.
- `enum backlight_scale` has `UNKNOWN`, `LINEAR` ("will increase brightness the
  same for each step") and `NON_LINEAR` (perceptual).

The only "0 = darkest/off" text is in the devicetree `brightness-levels`
binding (`leds/backlight/common.yaml`), which is a different interface.

**Maintainer direction: 0 is the minimum usable brightness, never off.** Hans de
Goede, 2023-07-12, reviewing the ASUS screenpad backlight driver
(<https://lkml.iu.edu/hypermail/linux/kernel/2307.1/05235.html>):

- He quotes the plan "The kernel must ensure that 0 means minimum brightness
  (so 0 should _never_ turn the backlight off)".
- He asks new drivers to "implement the new planned behavior for 0 from the
  start, with 0 meaning minimum *usable* brightness".
- He also warns against minimums so low "that the backlight is essentially off".

The driver's author (Barnabás Pőcze) agreed that `bl_power = 4` covers turning
the backlight off
(<https://lkml.iu.edu/hypermail/linux/kernel/2307.1/06826.html>).

**DRM direction (not merged as of v12, 2026-11-19).** Mario Limonciello's "Add
support for a DRM backlight capability" adds a connector `LUMINANCE` property
with range `1->max` once a backlight is attached. It still accepts 0 to turn the
display off on DPMS-off, and it can block legacy sysfs writes (`-EBUSY`) while a
luminance-aware compositor is in control
(<https://ratatoskr.run/dri-devel/2026/09/17528280/t>, a third-party mirror of
v8; lore.kernel.org returned 403 to automated fetches). This is about display
panels on DRM connectors. The T2 Touch Bar backlight is not tied to the
`appletbdrm` connector, so it does not apply directly.

**Not read:** Noralf Trønnes' 2020 DRM backlight helper (TLS failure), and the
2013 i915 minimum-brightness thread (lore 403).

**What this means for the continuous T2 scale:**

- Map `brightness` 0 to the minimum *usable* luminance, not to off. The
  calibrated minimum (11899 here) may be below that, because the doc reports
  flashing at low luminance. Measure where flashing stops before fixing the
  bottom of the range.
- Turn the bar off with `bl_power = 4`. The driver already does this:
  `update_status` checks `backlight_is_blank()` and sends report 1 state 4.
- Keep the fallback 3-step scale exactly as today (0 = off). It is existing ABI.
- Set `props.scale = BACKLIGHT_SCALE_LINEAR` only if luminance in report 3 is
  confirmed to be linear. Otherwise leave it `UNKNOWN`.

## tiny-dfr's expectations

From `src/backlight.rs` on `master`
(<https://github.com/AsahiLinux/tiny-dfr/blob/master/src/backlight.rs>):

- It picks the first `/sys/class/backlight` entry whose name contains
  `display-pipe`, `228600000.dsi.0` or `appletb_backlight`.
- It reads `max_brightness` and uses it only as an upper clamp.
- Active level: `cfg.active_brightness` in fixed mode. In adaptive mode it uses
  `sqrt(display / 509) * active_brightness + 1`, capped at
  `MAX_TOUCH_BAR_BRIGHTNESS = 255`.
- Idle: `1` after `3 × TIMEOUT_MS`, `0` after `6 × TIMEOUT_MS` or when the lid is
  closed.

On T2 today every active value is clamped to 2, so tiny-dfr only ever writes
0, 1 or 2. tiny-dfr is optional userspace software, so it does not set the
driver's scale. A wider T2 range would only need a tiny-dfr update, since its
values never go above 255.
