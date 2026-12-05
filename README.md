# Marquee

**Turn your Windows gaming PC into a console.**

Marquee is a fullscreen, controller-first game launcher for Windows. It starts with your PC,
shows every game you own in one beautiful library and gets you into a game in a couple of button presses.

[Русская версия](README.ru.md)

> **Status:** early development. There are no releases yet.

## Features

- **Console mode** — launches automatically on startup, optionally replacing the Windows desktop.
- **Controller first** — Xbox and DualSense controllers work everywhere; keyboard and mouse are supported too.
- **Steam library, automatically** — all installed Steam games show up on their own, with covers and artwork.
- **Your own games** — add any game by picking its `.exe`; artwork is fetched from SteamGridDB.
- **Back to the couch** — when you quit a game, Marquee comes right back.
- **Power menu** — sleep, restart or shut down the PC without touching a mouse.

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime (preinstalled on Windows 11)
- Steam — optional, only needed for the Steam library

## Installation

Download the latest installer from the [Releases](../../releases) page and run it.

## Controls

| Action | Xbox | PlayStation | Keyboard |
|---|---|---|---|
| Move | D-pad / left stick | D-pad / left stick | Arrow keys |
| Select | A | ✕ | Enter |
| Back | B | ○ | Esc |
| Options | Y | △ | Tab |
| Switch tabs | LB / RB | L1 / R1 | Q / E |
| Return to Marquee | Hold Guide | Hold PS | — |

## Building from source

You need [Node.js](https://nodejs.org) 20+, [Rust](https://rustup.rs) (stable) and the
[Tauri prerequisites](https://tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri dev     # run in development mode
npm run tauri build   # build the installer
```

The interface can be developed on macOS or Linux as well: platform-specific features are replaced
with sample data there.

## Contributing

Bug reports, ideas and pull requests are welcome. Please open an issue first for larger changes.

## License

[MIT](LICENSE)
