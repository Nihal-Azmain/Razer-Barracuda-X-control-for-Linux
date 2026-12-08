# Barracuda X Control

A small GTK4 / libadwaita desktop app for the **Razer Barracuda X** on Linux, a
stand-in for Razer Synapse.

| Feature | How |
|---|---|
| Headphone volume and mute | PipeWire node volume (`wpctl`) |
| Mic gain and mute | PipeWire node volume (`wpctl`) |
| 10-band equalizer, preamp, presets (built-in and your own) | PipeWire `filter-chain` virtual sink, adjusted live with `pw-cli set-param` |
| Sidetone (hear your own mic) | `pw-loopback` from the headset mic to the headset output |
| Make the headset the default output | `wpctl set-default` |
| Apply EQ and sidetone at login | XDG autostart entry running `barracuda-x-control --background` |

## Install

```bash
./install.sh
```

This installs to `~/.local` (no root). Then open **Barracuda X Control** from the app menu.
To remove it, run `./install.sh --uninstall`.

Requirements: PipeWire with WirePlumber, plus `python3-gi gir1.2-gtk-4.0 gir1.2-adw-1`
(present by default on Ubuntu 24.04 / Fedora GNOME).

You can also run it without installing: `./barracuda-x-control`.

## Notes and limitations

- **Battery level isn't available.** The dongle (USB `1532:0552`) has a vendor HID channel,
  but Razer hasn't documented its protocol. This app never sends unknown commands to the
  headset firmware.
- **THX Spatial Audio** is Windows-only software and isn't included.
- With *Route system audio through the equalizer* on, the app makes the EQ sink
  "Barracuda X (Equalizer)" the default output. Turning the EQ off moves audio back to
  the headset.
- If you unplug the dongle, the app stops the EQ and sidetone, so audio can't leak to
  your speakers. They start again when you plug the dongle back in, while the app or
  the login helper is running.
- Settings are stored in `~/.config/barracuda-x-control/`.
# Razer-Barracuda-X-control-for-Linux
