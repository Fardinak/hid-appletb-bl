# hid-appletb-bl

Out-of-tree (DKMS) development copy of the Linux T2 Mac Touch Bar backlight
driver, `drivers/hid/hid-appletb-bl.c`.

The mainline driver exposes only three states (off, dim, on). The firmware also
supports an absolute luminance in millinits and an automatic (ambient light)
mode, which this fork aims to expose through the backlight class so that
`brightnessctl`, desktop brightness keys and Touch Bar daemons get the full
range. See [docs/touchbar-backlight.md](docs/touchbar-backlight.md) for the
reverse-engineered protocol, and
[docs/driver-design-notes.md](docs/driver-design-notes.md) for review notes on
the current driver, its upstream history and userspace expectations.

## Base

The first commit is `drivers/hid/hid-appletb-bl.c` from Linux **v7.3**,
unmodified, so `git diff <first commit>` is the driver patch. Mainline differs
from v7.3 by one tree-wide change (`devm_kzalloc` → `devm_kzalloc_obj`, commit
4dd10fbbeb9c); rebase onto hid.git before submitting.

`hid-ids.h` is `drivers/hid/hid-ids.h` from v7.3, also unmodified. It is private
to `drivers/hid/` and not shipped in kernel header packages, so it is vendored
only to make the out-of-tree build work. It is not part of the patch.

Upstream: HID subsystem, `linux-input@vger.kernel.org`,
`git://git.kernel.org/pub/scm/linux/kernel/git/hid/hid.git`. Patches are sent by
email (`git format-patch` / `b4`), not GitHub pull requests.

## Build and load

```sh
make                                   # against the running kernel's headers
sudo rmmod hid_appletb_bl && sudo insmod ./hid-appletb-bl.ko
```

Or with DKMS:

```sh
sudo dkms add .
sudo dkms install hid-appletb-bl/0.1.0
```

Stop the Touch Bar daemon (tiny-dfr) before reloading the module: its upstream
systemd unit is bound to the backlight device.

## Tools

[tools/touchbar-bl-probe](tools/touchbar-bl-probe) reads and writes the
backlight's feature reports from userspace, for experiments.

## License

GPL-2.0, as the upstream driver (see the SPDX header in the source).
`tools/touchbar-bl-probe` is MIT.
