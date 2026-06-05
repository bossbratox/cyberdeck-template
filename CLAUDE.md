# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Raspberry Pi OS template for a pocket computer (cyberdeck) with a full TUI stack — no GUI, no X11. Everything runs in the framebuffer via fbterm and curses. The repo is a **template**: clone it, fill in `<YOUR_*>` placeholders, and deploy to a Pi.

## Commands

### Tests

```bash
# Run all unit tests
python3 -m pytest tests/test_*.py -v

# Run a single test file
python3 -m pytest tests/test_wifi_tui.py -v

# Integration smoke tests (run on the Pi after deploying)
bash tests/verify-phase-02.sh
```

There is no build step. Python apps use only stdlib — no pip install needed.

### Deploy to Pi

```bash
# Live deploy (writes to running system immediately)
bash deploy/sync-to-pi.sh

# Deploy + write to FAT32 persistent store (survives overlayroot reboots)
bash deploy/sync-to-pi.sh --persist

# Enable overlayroot SD card protection
bash deploy/sync-to-pi.sh --enable-overlay

# Disable overlay via killswitch (emergency recovery)
bash deploy/sync-to-pi.sh --test-killswitch
```

Requires key-based SSH. `PI=` in `deploy/sync-to-pi.sh` must be set to your `user@host`.

### Pet asset rebuild (after editing sprites)

```bash
cd config/opt-cyberdeck-pet
python3 build_assets.py   # PNG → RGB565 .raw
bash ../../deploy/sync-to-pi.sh
```

### Verify no placeholders remain before deploying

```bash
grep -rn YOUR_ config/ deploy/
```

## Architecture

### Directory layout convention

`config/` mirrors the Pi filesystem. Directory names encode the destination path:
`config/opt-cyberdeck-chat/chat_tui.py` → `/opt/cyberdeck-chat/chat_tui.py`

```
config/
  opt-cyberdeck-{chat,dash,reader,wifi,bt,pet,shell}/   app code
  opt-cyberdeck-shared/     shared libraries
  opt-cyberdeck-touch/      touchscreen-to-uinput translator
  usr-local-bin-*/          launcher scripts
  etc-systemd-*/            systemd units and drop-ins
  home-user-*/              dotfiles (.bash_profile, .fbtermrc, SSH config)
deploy/
  sync-to-pi.sh             main deploy script
  README-*.md               per-topic setup guides
tests/
  test_*.py                 pytest unit tests
  verify-phase-*.sh         integration smoke tests run on the Pi
```

### Session architecture

```
tty1
└── shell_daemon.py           # session leader; owns the terminal, manages app lifecycle
    ├── cyberdeck-pet.service # systemd user service; renders directly to /dev/fb0
    └── fbterm                # framebuffer terminal emulator
        └── term_wrapper.py   # PTY fork; intercepts F-key escapes
            ├── chat_tui.py
            ├── reader_tui.py
            ├── dash_tui.py
            ├── bt_tui.py
            └── wifi_tui.py
```

**App switching** goes through a Unix socket at `$XDG_RUNTIME_DIR/cyberdeck-shell.sock`. Any app calls `cyberdeck_switch.py SWITCH <app>` and `shell_daemon.py` handles the transition. State is persisted in `$XDG_RUNTIME_DIR/cyberdeck-shell.state` (JSON).

**F-key interception runs at four independent layers:**
1. Pet — direct `evdev` read
2. `term_wrapper.py` — escape sequence parser on the PTY
3. tmux — `bind -n F1..F7` key bindings
4. All curses TUIs — `KEY_F1..F7` + fallback escape parser for when the terminal eats them

### Shared libraries (`/opt/cyberdeck-shared/`)

| module | purpose |
|--------|---------|
| `cyberdeck_colors.py` | 8 curses color pairs (`CP_WHITE`, `CP_PINK_HEADER`, `CP_MINT`, `CP_DIM`, `CP_DIVIDER`, `CP_REASONING`, `CP_SELECTED_BG`, `CP_BLUE`) |
| `cyberdeck_touch.py` | touchscreen listener thread + trackpad support |
| `cyberdeck_ssh.py` | `ssh_run()` helper via ControlMaster multiplexing (`BatchMode`, 10s timeout) |
| `cyberdeck_status.py` | status bar (clock + battery %, MAX17048 I2C fuel gauge) |

### Curses TUI pattern

All TUI apps follow the same initialization sequence:
1. `curses.start_color()` → `cyberdeck_colors.init_colors()`
2. `cyberdeck_touch.find_touch_device()` → listener thread for touchscreen input
3. `cyberdeck_status.draw_curses(stdscr, row=0, right=True)` for the status bar
4. `select`-based raw input loop with escape sequence map for F-keys

### Overlayroot and persistent state

The root filesystem is copy-on-write — writes go to tmpfs and vanish on reboot. Persistent state lives in FAT32 at `/boot/firmware/persistent/`. `restore-persistent-state.service` copies it back to `/opt/`, `/usr/local/bin/`, etc. on every boot, before `tailscaled` and `getty@tty1` start. This is how deploys survive reboots under overlayroot.

### Pet framebuffer renderer

`pet_fb_main.py` renders directly to `/dev/fb0` in RGB565 — no PIL, no X11. Source art is RGBA PNG in `config/opt-cyberdeck-pet/fb_assets_source/`; `build_assets.py` compiles them to `.raw` binary assets. Sprite canvas is 240×336, backgrounds are 640×480.

### Chat TUI

`chat_tui.py` connects to any OpenAI-compatible `/v1/chat/completions` endpoint (SSE streaming). API URL is hardcoded at the top of the file; API key comes from `LLM_API_KEY` env var set in `~/.bash_profile` on the Pi.

## Customization placeholders

Before deploying, every `<YOUR_*>` value must be filled in. Key locations:

| file | what to set |
|------|-------------|
| `config/home-user-ssh-config` | Tailscale IPs for all machines |
| `config/opt-cyberdeck-chat/chat_tui.py` | LLM API endpoint (`API_URL`) |
| `config/opt-cyberdeck-dash/dash_tui.py` | SSH host aliases to monitor (`HOSTS` list) |
| `config/usr-local-bin-vault-sync` | `REMOTE`, `REMOTE_PATH`, `LOCAL_PATH` |
| `deploy/sync-to-pi.sh` | `PI="user@hostname"` |
| `config/etc-systemd-bt-keyboard.service` | BBQ10 Bluetooth MAC address |
| `config/etc-systemd-getty-autologin.conf` | Pi username |

## Hardware notes

- **GPM is permanently disabled.** It injects xterm mouse escape sequences that cause spurious F-key presses and display corruption. Do not re-enable.
- The `cyberdeck_touch.py` library translates Goodix capacitive touch events (`/dev/input/event0`) to curses input — this is separate from the `touch-to-mouse.service` uinput translator used by the pet.
- Battery percentage requires the MAX17048 I2C fuel gauge to be wired and the I2C bus enabled in `raspi-config`.
