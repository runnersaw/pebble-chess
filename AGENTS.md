# Pebble Chess — Agent Instructions

## Project Overview

This is **pebble-chess**, a standalone Pebble smartwatch chess watchapp written in C using the Pebble SDK (**SDK 4.44**, `pebble-tool` **5.4.0**). It exists specifically for **Aplite** (Pebble Classic), as Chess had to be removed from `pebble-games` on Aplite due to memory/storage constraints. Future multi-platform development is focused on `pebble-games`.

## Agent Skill

The official Pebble agent skill is installed at `.agents/skills/pebble-watchface/SKILL.md` (symlinked at `.claude/skills/pebble-watchface`). When building, modifying, or visually verifying Pebble watchapps or watchfaces, read `.agents/skills/pebble-watchface/SKILL.md` and follow its workflow.

## Supported Platforms

This app intentionally targets **Aplite only** (`targetPlatforms` in `package.json`):
- `aplite` (Pebble Classic — 144x168 rect, B&W, 24 KB RAM)

Do not expand `targetPlatforms` unless explicitly requested; multi-platform Chess lives in `pebble-games`.

## Commands

```bash
# Build the app for all platforms
pebble build

# Clean build artifacts
pebble clean

# Install the app on the Aplite emulator
pebble install --emulator aplite

# Screenshot the running emulator
pebble screenshot --scale 6 --no-open --emulator aplite screenshot.png
```

If you need more information on the `pebble` command or a sub-command, append `--help`.

## Verify Your Work

After every change, build, install, inspect the screenshot, and check logs. Do not stop at a successful build.

```bash
pebble build
pebble install --emulator aplite --logs   # streams APP_LOG output; Ctrl-C once the app is up
pebble screenshot --scale 6 --no-open --emulator aplite screenshot.png   # then view screenshot.png
pebble emu-button click select --emulator aplite                         # drive the app
pebble screenshot --scale 6 --no-open --emulator aplite screenshot.png   # check the new state
```

`pebble logs --emulator aplite` streams until Ctrl-C, so run it in a second terminal or in the background while interacting with the app, and stop it before moving on. Only keep a log connection open (`pebble logs`, `--logs`) while you actually need its output — on a physical watch (`--phone` / `--cloudpebble`), an open log stream keeps Bluetooth active and drains battery.

If the emulator gets into a bad state (wrong app, install timeout, crash dialog), reset it with:

```bash
pebble kill && pebble wipe
```

### Headless Environments

In environments without a window server (headless Linux, Docker, CI), add `--vnc` to **all commands that interact with the emulator**:

```bash
pebble install --emulator aplite --vnc
pebble screenshot --vnc --scale 6 --no-open --emulator aplite screenshot.png
pebble emu-button --emulator aplite --vnc click select
```

## Project Structure

```
src/             - C source and header files (chess.c, instructionHandler.c, settingsHandler.c, etc.)
resources/       - Chess piece bitmaps and raw data/instruction text files
package.json     - Pebble app metadata, resources, and targetPlatforms
wscript          - Pebble SDK waf build configuration
```

## SDK Documentation

Pebble SDK docs: https://developer.repebble.com/llms.txt. Fetch the `.md` version of any page before using an API.

- **Index of all pages**: https://developer.repebble.com/llms.txt
- **Symbol index (C & PebbleKit JS)**: https://developer.repebble.com/api-index.json
- **Markdown pages**: Append `.md` to any documentation URL (e.g. `https://developer.repebble.com/guides/events-and-services/buttons.md`).
- **SDK 4.44 notes**:
  - Manifest Version 2 is the default; any PebbleKit JS network/location/timeline/microphone access must be declared in `usesPermissions` (`pebble convert-manifest`).
  - The timeline web API is no longer available; use local pins instead (`https://developer.repebble.com/guides/pebble-timeline/timeline-local-pins.md`).

## Emulator Button Control

```bash
# Click a button (press and release)
pebble emu-button click select --emulator emery

# Long press (e.g., 2 seconds to exit app)
pebble emu-button click back --duration 2000 --emulator emery

# Repeat clicks (e.g., scroll down 5 times)
pebble emu-button click down --repeat 5 --emulator emery
```

**Actions:** `click`, `push`, `release`  
**Buttons:** `back`, `up`, `select`, `down`

## AI Code Review Guidelines

- Whenever making UI changes, run `pebble screenshot --scale 6 --no-open --emulator aplite screenshot.png` and visually inspect the screenshot.
- Check Aplite memory usage (24 KB RAM limit) after any changes.
