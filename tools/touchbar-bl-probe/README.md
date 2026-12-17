# touchbar-bl-probe

Decodes, reads and writes every feature report of the T2 Touch Bar backlight
(USB `05ac:8102`), by usage. It was used for the experiments in
[docs/touchbar-backlight.md](../../docs/touchbar-backlight.md).

It is a separate program: not part of the driver patch or the DKMS build.

```sh
cargo build --release
./target/release/touchbar-bl-probe info          # decode the report layout, no root
sudo ./target/release/touchbar-bl-probe shell    # interactive; type `help`
sudo ./target/release/touchbar-bl-probe restore  # after the probe was killed
```

`shell` detaches the kernel driver through usbfs and gives it back on exit. Stop
the Touch Bar daemon first (`waystripd` or `tiny-dfr`).

It also paints a test pattern, which needs the Touch Bar in display mode (USB
configuration 2). With Waystrip stopped the bar is in firmware-keys mode, so
either pass `--no-paint`, or switch by hand and back:

```sh
sudo /usr/lib/waystrip/waystrip-touchbar-mode display
sudo ./target/release/touchbar-bl-probe shell
sudo /usr/lib/waystrip/waystrip-touchbar-mode keyboard
```

## License

MIT ([LICENSE](LICENSE)), unlike the driver, which is GPL-2.0.
