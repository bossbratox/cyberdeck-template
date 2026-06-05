# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Raspberry Pi 3A+ TUI "operating system" template — no X11, no desktop. Pure terminal stack built for a 640×480 Waveshare 3.5" DSI touchscreen + BBQ10 BLE keyboard. The `config/` tree mirrors the Pi's filesystem layout; files are deployed verbatim via `deploy/sync-to-pi.sh`.

Before deploying, fill all `YOUR_*` placeholders: `grep -rn YOUR_ config/ deploy/`  
Full checklist: `CUSTOMIZE.md`

---

## Commands

```bash
# Tests
pytest tests/                          # all unit tests
pytest tests/test_phase06_shared.py    # single test file
bash tests/verify-phase-04.sh          # integration smoke test

# Deploy to Pi (requires SSH ControlMaster to PI host)
bash deploy/sync-to-pi.sh              # live deploy (overlay-aware)
bash deploy/sync-to-pi.sh --persist    # write to FAT32 persistent store
bash deploy/sync-to-pi.sh --enable-overlay  # activate overlayroot on next reboot

# Pet sprite pipeline
cd config/opt-cyberdeck-pet
python3 build_assets.py                # PNG → RGB565 .raw framebuffer assets
```

---

## Architecture

```
tty1
└── shell_daemon.py          ← session leader, owns tty1, Unix socket server
    ├── cyberdeck-pet.service ← systemd user service, direct framebuffer (RGB565)
    └── fbterm               ← framebuffer terminal emulator
        ├── term_wrapper.py  ← PTY fork, intercepts F1–F7 escape sequences
        │   └── bash
        └── [active TUI app] ← swapped in/out by shell_daemon
            chat_tui.py | dash_tui.py | reader_tui.py | wifi_tui.py | bt_tui.py
```

**App switching:** F-keys flow through 4 layers (pet evdev → term_wrapper PTY → tmux → curses). Any layer calls `cyberdeck_switch.py`, which sends `SWITCH <app>` over `/run/user/{uid}/cyberdeck-shell.sock` to `shell_daemon.py`. Daemon kills current fbterm app, spawns the new one.

**F-key map:** F1=term F2=chat F3=pet F4=reader F5=dash F6=wifi F7=bt

**Shared libs** (imported by all TUIs from `/opt/cyberdeck-shared/`):
- `cyberdeck_colors.py` — 8 curses color pairs; all apps call `init_colors()` and use named constants (`CP_WHITE`, `CP_PINK_HEADER`, `CP_MINT`, etc.), never raw pair numbers
- `cyberdeck_touch.py` — evdev listener for the uinput mouse device produced by `touch-to-mouse.py`; provides `find_touch_device()` + `start_touch_listener(callback)`
- `cyberdeck_ssh.py` — thin wrapper: `ssh_run(host, cmd, timeout=10)` → `(rc, stdout, stderr)`; uses ControlMaster for multiplexing
- `cyberdeck_status.py` — status bar (clock + MAX17048 battery %); all TUIs call `draw_curses(stdscr, ...)`

**Overlayroot / SD card protection:** The overlay stack (tmpfs over ext4) means live changes are ephemeral. `sync-to-pi.sh` detects overlay state, disables it for deployment, then re-enables it. Persistent state survives via FAT32 `/boot/firmware/persistent/` + `restore-persistent-state.service` on boot.

---

## Conventions

**File naming:** `config/` filenames encode destination paths — hyphens replace slashes. `opt-cyberdeck-chat/chat_tui.py` deploys to `/opt/cyberdeck-chat/chat_tui.py`.

**Standard TUI imports:**
```python
sys.path.insert(0, "/opt/cyberdeck-shared")
from cyberdeck_colors import init_colors, CP_WHITE, CP_PINK_HEADER, CP_MINT, CP_DIM
from cyberdeck_touch import find_touch_device, start_touch_listener
import cyberdeck_status

sys.path.insert(0, "/opt/cyberdeck-shell")
from cyberdeck_switch import switch_to
```

**F-key handling:** Every TUI defines the same `_ESC_SEQ_MAP` dict covering VT100, Linux console, and xterm variants, then calls `switch_to(app_name)`. Copy the pattern from any existing TUI.

**Graceful degradation is expected:** no shell daemon → `switch_to()` returns False; no MAX17048 → battery shows `--`; no touch device → keyboard only. Don't break if hardware is absent.

**Pet sprites:** Source PNGs live in `fb_assets_source/` (excluded from git per `.gitignore`). `build_assets.py` converts to RGB565 `.raw` files in `fb_assets/`. The pet framebuffer code reads `.raw` directly — never PNG at runtime.

**No venv, no package manager.** Dependencies are system `apt` packages (`python3-evdev`, `python3-smbus2`, etc.). If adding a new dep, it needs to land in the deploy script.
