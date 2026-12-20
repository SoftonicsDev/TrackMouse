# TrackMouse

Turn your Magic Mouse touch surface into a trackpad — right from the menu bar.

## Features

- **Touch cursor** — one finger on the surface moves the cursor
- **Touch click** — tap the surface to click (right side = right click)
- **Two-finger scroll** — native scrolling while the app is running
- **Cursor speed** — Slow / Medium / Fast presets
- **Setup & Permissions** — first-run guide with Accessibility permission status
- **Launch at login** — enabled by default
- **About** — app info and copyright (Softonics)

## Gestures

| Gesture | Action |
|---|---|
| 1 finger slide | Move cursor |
| 1 finger tap | Left click (right half of surface = right click) |
| 2 finger slide | Scroll |

## Build and run (on your Mac)

1. `./build.sh`
2. `open TrackMouse.app`
3. Grant Accessibility permission when prompted (System Settings → Privacy & Security → Accessibility), then relaunch.

## Notes

- Uses Apple's private MultitouchSupport framework, so a macOS update can break it.
- When all features are off, the app doesn't touch the mouse — normal one-finger scroll works.
- Requires macOS 11 Big Sur or later.
