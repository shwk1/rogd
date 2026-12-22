# Changelog

## Unreleased

- **TUI**: new default flat theme with rounded borders and a ROG red accent kept for the app name and the selection; data uses a neutral tone. The Neo-Win98 look stays available with `theme = "win98"` in `~/.config/rogd/tui.toml`. The selected row now highlights only its label, so its bar keeps its color (it used to turn into a white dithered block). The header reads `ROGD · <model>` from DMI.
- **Keys**: Fn+F2/Fn+F3 (`KEY_KBDILLUMDOWN`/`UP`) now lower/raise the keyboard brightness through HID when the kernel exposes no `kbd_backlight` LED (on the G614PR the desktop had nothing to adjust). New hotkey actions `brightness_up`, `brightness_down` and `cycle_aura_mode` (next Aura effect keeping color, speed and zone); bind Fn+F4 (`202`) with `m5_action = "cycle_aura_mode"`.
- **Fix**: a charge limit set with `rogctl battery limit` or the TUI is now saved in `state.json` and survives resume, `rogctl restore`, the end of a rule, and reboots. It used to be silently replaced by the config's `charge_limit` (always set by the NixOS module).
- **Fix**: `rogctl caps` now reports hotkeys on laptops that only expose `Asus WMI hotkeys` (such as the FX505DD), whose vendor ID is `0000`.
- **Probe**: `rogctl probe --dump` now includes the brightness of `*::kbd_backlight` LEDs.

## 1.0.1 "Karane" — 2026-12-13

- **TUI**: translated all UI labels, tabs, shortcuts, and warnings to English; removed the `Daemon OK` / `Sin daemon` status badge from the header.
- **Docs**: translated `SECURITY.md`, `GLOSSARY.md`, and ADRs to English and simplified prose across `README.md`, `SECURITY.md`, `CHANGELOG.md`, `GLOSSARY.md`, and `docs/adr/`.

## 1.0.0 "Karane" — 2026-12-13

First stable release. The project is no longer tied to the G614PR: it detects what each ASUS ROG/TUF laptop supports (the G614PR remains the reference model).

### Highlights
- **Capability detection** (`rogctl caps`): discovers power limits, fans, profiles, Aura/LampArray LEDs, M4/M5/Copilot keys, and charge limit instead of assuming them. Missing capabilities return `ERR`.
- **Automatic rules**: `[[rule]]` blocks switch profiles, limits, or lighting by AC state, running process, or CPU temperature (with hysteresis). `rogctl rules` shows the active rule.
- **TUI**: adds a Monitor tab with 5-minute graphs (CPU temperature, fans, battery), hides unsupported tabs and controls, and simplifies labels with shortcuts in the bottom bar. Terminals smaller than 110×30 show a resize notice.
- **Security**: hardens the socket (peer credentials, line-size limit, timeouts) and systemd unit (`ProtectSystem=strict`, syscall filter, restricted address families). Reports read-only firmware attributes without writing to them and stops logging read-only queries.
- **Resume**: restores lighting, keyboard brightness, and the configured charge limit after suspend or hibernate.
- **Installation**: adds `rogctl doctor`, `rogctl migrate-asusctl`, refusal to start while `asusd` is active, packages for Arch (PKGBUILD), Debian (`cargo-deb`), and Fedora (RPM spec), a NixOS module, and CI release binaries.
- **Testing without hardware**: adds `--sys-root` fake sysfs trees, `rogctl probe --dump` to contribute fixtures, and a Google Colab notebook.

### Breaking changes: everything is now named `rogd`
| Before | Now |
| :--- | :--- |
| `rog-g614d` (binary, `rog-g614d.service`) | `rogd`, `rogd.service` |
| `/run/rog-g614d.sock` | `/run/rogd.sock` |
| `/etc/rog-g614/config.toml` | `/etc/rogd/config.toml` |
| `/var/lib/rog-g614/state.json` | `/var/lib/rogd/state.json` |
| `~/.config/rog-g614/rgb_presets.json` | `~/.config/rogd/rgb_presets.json` |
| NixOS `services.rog-g614`, `rog-g614-resume.service` | `services.rogd`, `rogd-resume.service` |
| Package / crate `rog-g614` | `rogd` |

This release drops all compatibility aliases. To keep your settings when upgrading:

```bash
sudo mv /etc/rog-g614 /etc/rogd                # packages only; NixOS generates the config
sudo mv /var/lib/rog-g614 /var/lib/rogd        # saved lighting and brightness
mv ~/.config/rog-g614 ~/.config/rogd           # TUI RGB presets
```
