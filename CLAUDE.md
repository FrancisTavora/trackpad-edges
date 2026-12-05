# CLAUDE.md

trackpad-edges: Zenbook-style edge swipes for Linux touchpads. Left edge = volume, right edge =
brightness of the laptop screen and external monitors (DDC/CI, matched by nits), top edge =
keyboard light. One Python process (`trackpad_edges.py`) run as a systemd system service.
Public repo, see LICENSE; README.md is the user guide.

## Layout

- `trackpad_edges.py`: everything (evdev reader, swipe detector, volume/brightness backends per desktop)
- `install.sh` / `uninstall.sh`: POSIX `sh` installer (pacman/dnf/apt/zypper), loads `i2c-dev` and
  `uinput`, installs `trackpad-edges.service`, runs `--check`
- `trackpad-edges.conf.example`: config template, installed as `/etc/trackpad-edges.conf`
- `tests/`: unit tests, uinput kernel tests, `distros.sh` (installer in docker per distro)

## Run and test

```bash
sudo sh install.sh                        # install/update; --no-deps, --uninstall [--purge]
trackpad_edges.py --check                 # diagnose
python3 -m unittest discover -s tests     # unit + kernel tests (kernel ones need /dev/uinput, else skipped)
sh tests/distros.sh                       # installer on each distro family (docker or DOCKER=podman)
```

## Notes

- Needs Python 3.8+, python-evdev, ddcutil, libnotify; systemd.
- Swipe feel must not change: a test replays random swipes through the original detector.
- Side swipes starting in the top 20% and the top edge's corners (17% each) are ignored so the
  ASUS NumberPad driver keeps working.
- `local.toml` is a git-ignored local file.
