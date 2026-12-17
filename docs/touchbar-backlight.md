# Touch Bar backlight on T2 Macs

How the Touch Bar backlight on Intel Macs with the T2 chip is controlled, and
how much of that the mainline driver uses. This doc covers interface 0 of the USB
device `05ac:8102`.

The sources are:
- **Kernel source**: `hid-appletb-bl.c` (identical to Linux v7.3), checked
  against the v7.3 HID core, usbhid and backlight code.
- **The report descriptor**, read from sysfs and decoded.
- **Feature report experiments** on a MacBookPro16,2 in December 2026, from
  Linux and from macOS.

The **Status** column in the report tables gives the evidence for each meaning:

- **confirmed**: written, with the result visible on the bar.
- **readback**: values read back consistently, but a write showed nothing.
- **guess**: inferred from the descriptor alone.

## Summary

The firmware sets the Touch Bar light level as an **absolute luminance**
(report 3). Its scale reads as millinits, from 11899 to 357099 on the test
machine, about 11.9 to 357 nits. The firmware either chooses that luminance
from the ambient light sensor (**automatic mode**, the default) or keeps a
value written by the host (**manual mode**). Report 4 selects the mode.

The mainline driver, `hid-appletb-bl`, writes only the **display state**
(report 1): on, dim or off. On shows 100% of the current luminance and dim
shows 10% of it. The driver never reads or writes reports 3 and 4. Linux
therefore can't raise the light above what the firmware has chosen, and the
backlight class device has `max_brightness = 2`.

The T2 stores the mode and the luminance. They survive reboots and switching
between macOS and Linux.

## Hardware layout

The device is USB `05ac:8102`, "Touch Bar Backlight", behind the T2's virtual
USB host controller (`t2bce_vhci`). usbhid binds both interfaces. The Touch Bar
display is a separate device, `05ac:8302`, driven by `appletbdrm` and
`hid-appletb-kbd`.

| Interface | Application collection | HID driver | Function |
|---|---|---|---|
| 0 | `0xff12:0x0001` | `hid-appletb-bl` | **Touch Bar backlight** (rest of this doc) |
| 1 | `0xff00:0x000f` | `hid-apple` | **Keyboard backlight** (LED `:white:kbd_backlight`) |

Both HID drivers match `05ac:8102`, and each refuses the other's interface:

- `hid-apple` (`apple_magic_backlight_init`) returns `-ENODEV` unless the first
  collection's usage is `0xff00000f`.
- `hid-appletb-bl` returns `-ENODEV` unless it finds usages `0xff120020` and
  `0xff120021` in the same feature report.

`hid-quirks.c` lists the device as having a special driver, so `hid-generic` does
not bind to it while `hid-appletb-bl` is enabled.

Interface 1 has a similar luminance field, but it controls the keyboard. That
field has logical range 100..14660, and unlike anything on interface 0 it
declares a unit: cd/m² with exponent −3, which is millinits. `hid-apple` sets
the keyboard backlight to 0 when it probes, so rebinding interface 1 turns the
keyboard backlight off.

**No hidraw node.** `hid-appletb-bl` starts the device with
`hid_hw_start(hdev, HID_CONNECT_DRIVER)` (`hid-appletb-bl.c:131`). In
`hid_connect()` that flag only marks the device as claimed. It does not
connect hidinput, hiddev or hidraw, so interface 0 has no `/dev/hidrawN`
(interface 1 does). From userspace, reports 3 and 4 can only be reached by
detaching the kernel driver from the USB interface. usbfs refuses
interface-recipient control transfers on an interface that another driver has
claimed.

## Interface 0 feature reports

The descriptor below was decoded from
`/sys/bus/hid/devices/0003:05AC:8102.*/report_descriptor`.

- **Byte offsets** include the report ID at byte 0.
- **Integers** are little-endian.
- **Ranges** are logical; the physical range is given where it differs.

Except for report 5 `0x62`, no field on this interface declares a unit.

### Report 1: display state (11 bytes)

This is the only report the mainline driver writes.

| Usage | Bytes | Range | Meaning | Status |
|---|---|---|---|---|
| `0x20` | 1 | 1..4 | **Command.** Write 1 to apply the state, as the driver always does. Reads back 5 when on and 4 when off. 5 is outside the declared range. | confirmed (write 1) / readback |
| `0x21` | 2 | 1..4 | **State:** 1 on, 3 dim, 4 off. State 2 is another preset with a 0.15 scale. | confirmed |
| `0x22` | 3–6 | 0..100000 (phys 0..100) | Always reads 0, and writes have no visible effect. | — |
| `0x23` | 7–10 | 0..1000 (phys 0..1) | The state's scale factor: 1.000 on, 0.150 state 2, 0.100 dim. The firmware recomputes it. | readback |

### Report 3: luminance (14 bytes)

| Usage | Bytes | Range | Meaning | Status |
|---|---|---|---|---|
| `0x10` | 1 | 1..2 | **Command.** Write 2 to set the luminance. Reads back 3, which is outside the declared range. | confirmed |
| `0x11` | 2–5 | 0..2000000 (phys 0..2000) | **Luminance.** In automatic mode it follows the ambient light sensor. | confirmed |
| `0x12` | 6–9 | 0..1000 (phys 0..1) | Seen: 34, 41, 51, and 990 after a manual set to the maximum. Possibly a normalized level. | guess |
| `0x13` | 10–13 | 0..100000 (phys 0..100) | Always 0. | — |

**Why the luminance is read as millinits.** The descriptor declares no unit for
`0x11`. The millinit reading rests on three things:

- its 1000:1 logical-to-physical ratio
- the keyboard backlight field on interface 1, which has the same ratio and
  declares cd/m² with exponent −3
- the macOS results

### Report 4: brightness configuration (116 bytes)

| Usage | Bytes | Range | Meaning | Status |
|---|---|---|---|---|
| `0x40` | 1–2 | 1..1 | Always 1. | — |
| `0x41` | 3 | 1..2 | **Mode:** 1 manual, 2 automatic (light sensor). | confirmed |
| `0x42` | 4–7 | 0..2000000 (phys 0..2000) | **Minimum luminance.** 11899 on the test machine. | confirmed (macOS) |
| `0x43` | 8–11 | 0..2000000 (phys 0..2000) | **Maximum luminance.** 357099 on the test machine. | confirmed (macOS) |
| `0x44` | 12–13 | 0..10 (phys 1..10) | Reads 0. Perhaps the number of points in a curve. | guess |
| `0x45` | 14–15 | 1..11 | Reads 0, which is outside the declared range. | — |
| `0x46` | 16–19 | 0..100000 (phys 0..100) | Reads 0. | — |
| `0x47` | 20–67 | 12 × 0..100000000 (phys 0..100000) | All zero. The shape suggests the ambient-light half of a curve. | guess |
| `0x48` | 68–115 | 12 × 0..2000000 (phys 0..2000) | All zero. Probably the luminance half of that curve. | guess |

The same minimum and maximum (11899 and 357099) appear as hard-coded defaults
in an out-of-tree driver for T1 Macs (see [Other platforms](#other-platforms)).
They may be fixed for the panel model rather than calibrated per unit.

When writing report 4, get it from the device first and change only byte 3.
Every other byte must go back unchanged.

### Reports 2 and 5, and input report 6

- **Report 2** (15 bytes): `0x31` (1..2) reads 2, `0x32` reads 0, and `0x50`
  reads 1. `0x51` is a 64-bit field that increases slowly (3870602 → 3870762
  over several hours). Its meaning is unknown.
- **Report 5** (13 bytes): `0x60`, `0x61` and `0x62` all read 0. `0x62` is the
  only field on this interface with a unit: seconds with exponent −3
  (milliseconds), range 1..60001. It may be a fade or timeout duration.
- **Input report 6** (10 bytes): carries `0x31` and the 64-bit `0x51`. The driver
  claims the device, and the interrupt endpoint is open, so HID core parses each
  input report. HID core extracts at most 32 bits per field. It warns once
  per boot, under the bound driver's name:
  `hid-appletb-bl 0003:05AC:8102.XXXX: hid_field_extract() called with n (64) > 32!`.
  The warning is harmless. The driver ignores input reports.

### Full descriptor

```
0612ff0901a10185030910150125023501450275089501b102091115002780841e00350046d00775209501b1020912150026e8033500450175209501b1020913150027a08601003500456475209501b10285010920150125043501450475089501b1020921150125043501450475089501b1020922150027a08601003500456475209501b1020923150026e8033500450175209501b10285020931150125023501450275089501b1020932150027a08601003500456475209501b1020950150125013501450175089501b1020951150027ffffffff350047ffffffff75409501b10285040940150125013501450175109501b1020941150125023501450275089501b102094215002780841e00350046d00775209501b102094375209501b10209441500250a3501450a75109501b10209451501250b3501450b75109501b1020946150027a08601003500456475209501b102094715002700e1f505350047a08601007520950cb102094815002780841e00350046d0077520950cb10285050960150027ffffff7f3500450175209501b1020961150027ffffff7f3500450175209501b1020962660110550d15012761ea000035004760ea000075209501b102850655006500093115012502350145027508950181020951150027ffffffff350047ffffffff754095018102c0
```

## Setting the luminance

Each step uses a HID class request on interface 0, wIndex 0:

- **Get:** GET_REPORT, `bmRequestType 0xa1`, `bRequest 0x01`
- **Set:** SET_REPORT, `bmRequestType 0x21`, `bRequest 0x09`

wValue is `0x0300 | report ID`, a feature report. Get each report first, change
only the bytes named, and set it back:

1. **Report 4**: byte 3 = 1 (manual).
2. **Report 3**: byte 1 = 2. Bytes 2–5 = the luminance, clamped to report 4's
   minimum and maximum.
3. **Report 1**: byte 1 = 1, byte 2 = 1 (on).

This was tested from Linux with the kernel driver detached from interface 0.
Luminance values of 50000, 150000 and 357099 visibly stepped the bar from dim
to medium to full.

To return to automatic mode, set report 4 byte 3 = 2. The firmware then chooses
the luminance again.

## What the mainline driver does

The following is from `hid-appletb-bl.c` and the v7.3 core code it calls.

**Probe:**

- It finds `0x20` and `0x21` with `hid_find_field()` and requires them to be in
  the same feature report.
- It starts the device with `HID_CONNECT_DRIVER` (no hidraw, hidinput or hiddev).
- It applies the `brightness` module parameter, which defaults to 2.
- It registers `/sys/class/backlight/appletb_backlight` as `BACKLIGHT_RAW` with
  `max_brightness = 2`.

**Brightness writes** (`appletb_bl_set_brightness`, `hid-appletb-bl.c:47`):

- It sets `0x20 = 1`, and sets `0x21` from `appletb_bl_brightness_map`:
  0 → 4 (off), 1 → 3 (dim), 2 → 1 (on).
- It sends report 1 with `hid_hw_request(..., HID_REQ_SET_REPORT)`. usbhid
  builds the outgoing report from the kernel's copy of every field in
  report 1.
- The fields the driver doesn't set (`0x22`, `0x23`) are sent as 0. The fields
  are zero-allocated when the descriptor is parsed (`hid_register_field`). The
  driver never issues GET_REPORT, and usbhid only reads reports at start for a
  connected hiddev (`usbhid_init_reports`) or for hidinput's resolution
  multiplier. Neither is connected here.
- Before the first write after the bar was off, it calls
  `hid_hw_power(PM_HINT_FULLON)`, which in usbhid takes a
  `usb_autopm_get_interface()` reference. After writing off, it calls
  `PM_HINT_NORMAL` and drops the reference. This keeps the interface out of
  USB autosuspend while the bar is lit. On the test machine the USB device's
  `power/control` is `on`, so autosuspend is disabled there anyway.

**Never touched:** reports 2 through 5.

**Blanking and suspend:**

- `update_status` sends off whenever `backlight_is_blank()` is true. That covers
  `bl_power` other than on, and the core's suspended or fb-blank states.
- The ops set `BL_CORE_SUSPENDRESUME`. On system suspend the backlight core
  marks the device suspended and calls `update_status`, which turns the bar off.
  On resume it restores the cached level.

**No `get_brightness`:** `actual_brightness` reports the cached value, not
the device state.

**Remove:** it writes off, closes the device and stops it.

**Module parameter** `brightness`: 0 off, 1 dim, 2 on (the default). The code
only clamps the upper bound (`hid-appletb-bl.c:145`). A negative value indexes
before `appletb_bl_brightness_map`.

## Why the bar is dim on Linux

In automatic mode, indoors, the firmware chooses about 25–32 nits. The kernel's
on state then gives about 30 nits, and dim about 3 nits.

Linux never changes the mode. It runs in whatever mode the T2 has stored. After
manual mode at 357099 was set from macOS, the next Linux boot showed a much
brighter bar at the kernel's level 2. The flicker seen at low luminance did
not occur.

## History of the three-level interface

Ronald Tschalär's T1-era driver (`apple-touchbar`, posted in 2021 and reposted
by t2linux in February 2023) already used `0x20`/`0x21` for exactly three
display states, which it used to dim and turn off the bar when idle. Its own
description:

> one of which has been determined to allow for controlling of the touch bar's
> brightness: off (though touches are still reported), dimmed, and full
> brightness.

That driver defined dim as state 2. Mainline `hid-appletb-bl` uses state 3 on
T2 (<https://lkml.iu.edu/hypermail/linux/kernel/2302.1/02829.html>).

Kerem Karabay's `hid-appletb-bl` was merged in v6.15
(commit 1fd41e5e3d7c). It kept the three states and exposed them through the
backlight class. Its commit message, and the review of v3 in August 2024
(<https://lkml.iu.edu/hypermail/linux/kernel/2408.1/03043.html>), say nothing
about reports 3 and 4 or about the choice of `HID_CONNECT_DRIVER`. Tschalär's
driver also used `HID_CONNECT_DRIVER` (together with `HID_CONNECT_HIDINPUT` for
its keyboard interface). The companion driver `hid-appletb-kbd` uses
`HID_CONNECT_HIDINPUT` only. None of these drivers creates a hidraw node.

## Other platforms

- **T1 Macs**: an out-of-tree `appletbdrm` fork
  (<https://github.com/sunplex07/appletbdrm>) drives the same `0xff12` page.
  Its report IDs are shifted by one: report 3 is display state (1 off, 2 on),
  report 4 is luminance, and report 5 is the 116-byte configuration with the
  mode at byte 3. Its defaults are 11899 and 357099 millinits.
- **macOS on T2**: `IOHIDDeviceSetReport()` on the device matching vendor
  `0x05ac`, product `0x8102`, usage page `0xff12`, usage 1 works without root
  and without exclusive access. The minimum and maximum in report 4 were
  confirmed from macOS. `DFRDisplaySetBrightness`, which sends an `SBTN`
  message over the Touch Bar display protocol, was not usable on the test
  machine: its getter returned `0xe00002c7` (unsupported).

## Notes for experiments

[tools/touchbar-bl-probe](../tools/touchbar-bl-probe) does the detaching and the
raw report reads and writes described here.

- **Stop the Touch Bar daemon** (tiny-dfr) before detaching or reloading the
  driver. Upstream tiny-dfr's unit has
  `BindsTo=dev-tiny_dfr_backlight.device`, a systemd alias its udev rules give
  to `appletb_backlight`. The daemon also fails if the sysfs file disappears
  while it is writing to it.
- **Don't send report 1 back as read.** A read-modify-write copies `0x20 = 5`
  into the write. That value is out of range and isn't the apply command, so
  the write has no visible effect. Set `0x20 = 1` explicitly.
- **Report 1 can't raise the light** above the firmware's current luminance. In
  automatic mode, indoors, writes to report 1 look like they do nothing.

## Open questions

- The meaning of report 1 `0x22`, report 3 `0x12`/`0x13`, and reports 2 and 5.
- Whether filling the `0x47`/`0x48` curve changes automatic mode.
- Whether manual mode survives system suspend, where the driver turns the bar
  off and back on, and a full power-off.
- Whether the minimum and maximum luminance differ between machines.
- The luminance below which the bar flickers, and whether dim (`0x21 = 3`)
  affects it.
- Whether the luminance scale is linear.
