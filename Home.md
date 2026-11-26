<p align="center"><img src="hyprtk-banner.png" alt="hyprtk-file-manager — part of the hyprtk suite" width="100%" /></p>

# hyprtk-file-manager

A fast, keyboard-first file manager for the hyprtk desktop: Qt 6 QML
(Quickshell) on the front, a Python backend behind it. Clean like Nautilus,
with the power of Dolphin and Yazi one shortcut away. It follows the suite's
live pywal theme and ships as the default `Super+F` / `inode/directory` handler.

**Current version: 1.9.3** · GPL-3.0 · [Source](https://github.com/hyprtk/hyprtk-file-manager)

## Highlights

- Async, virtualized listings that stay responsive in huge directories
- List, grid and compact views; tabs, history, breadcrumb and `Ctrl+L`
- Optional dual pane, drag and drop, marquee selection
- Copy, move, rename, trash, permanent delete, conflict handling, task queue
- Multi-level undo/redo and batch rename with live preview
- Quick Look previews (image, video, PDF, text, metadata) and properties
- Places, devices (UDisks2 mount/eject) and network shares (SMB/NFS/AFP)
- Instant filter, recursive search, command palette and full keyboard control
- **Open With…** chooser for any registered application
- Editable right-click menu, configurable from the settings dialog
- Elevated mode with a clear "running as root" banner

## Quick start

```sh
git clone https://github.com/hyprtk/hyprtk-file-manager.git
cd hyprtk-file-manager
./install.sh
hyprtk-fm
```

Requirements are `qs` (Quickshell) and Python 3.10+, plus PyGObject, GIO and
UDisks2 for network and device features. See [Installation](Installation) for the full
per-distro package lists and optional tools.

## Documentation

- [Installation](Installation) — dependencies, install methods, defaults, uninstall
- [Usage](Usage) — shortcuts, views, file operations, previews, search
- [Settings](Settings) — every preference, including the context menu editor
- [Network Shares](Network-Shares) — discovery, authentication, keyrings, Places
- [Root and Permissions](Root-and-Permissions) — elevated file manager, banners, root terminal
- [Troubleshooting](Troubleshooting) — common issues and fixes
- [Development](Development) — layout, local QA, release and vendoring

---

## Part of the hyprtk suite

hyprtk is one desktop kept in twelve repositories — this wiki documents one of
them, and every project installs or configures part of the same pywal-themed,
Arch-first Hyprland setup:

| project | what it is |
| --- | --- |
| [**dotfiles**](https://github.com/hyprtk/dotfiles) | the desktop itself: the any-distro installer, the Hyprland Lua config, themes and 60+ scripts |
| [**hyprtk-bar-qt**](https://github.com/hyprtk/hyprtk-bar-qt) | the Qt6/QML (Quickshell) bar: launcher, notifications, tray, quick settings, desktop widgets |
| [**hyprtk-fm**](https://github.com/hyprtk/hyprtk-file-manager) | the Qt6/QML file manager — default for `Super+F` and `inode/directory` |
| [**hyprtk-editor**](https://github.com/hyprtk/hyprtk-editor) | the Qt Quick text editor — default for `text/plain` and `text/markdown` |
| [**hyprtk-term**](https://github.com/hyprtk/hyprtk-term) | the Qt Quick terminal: libvterm core, tabs, scrollback search, pywal palette |
| [**hyprtk-calc**](https://github.com/hyprtk/hyprtk-calc) | the Qt Quick calculator: exact decimal arithmetic, three modes |
| [**hyprtk-shot**](https://github.com/hyprtk/hyprtk-shot) | the screenshot tool: frozen overlay, crop grips, annotations, window picker, pin to screen |
| [**hyprtk-rec**](https://github.com/hyprtk/hyprtk-rec) | the screen recorder: wf-recorder/wl-screenrec, mixed audio, GIF, trim, HUD |
| [**hyprtk-system-manager**](https://github.com/hyprtk/hyprtk-system-manager) | the suite's System Settings: displays, users, appearance, fonts, network, updates and suite app settings |
| [**config-manager**](https://github.com/hyprtk/hyprtk-hyprland-config-manager) | the Hyprland settings GUI, opened from the bar's Settings |
| [**hyprtk-usb**](https://github.com/hyprtk/hyprtk-usb) | writes a hyprtk ISO to a USB stick, with optional persistence |
| [**Hyprtk-ISO-Creator**](https://github.com/hyprtk/Hyprtk-ISO-Creator) | builds the installable ISO: `airootfs`, package lists, first-run seed |

Wikis: [dots](https://github.com/hyprtk/dotfiles/wiki) · [bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki) · [file-manager](https://github.com/hyprtk/hyprtk-file-manager/wiki) · [terminal](https://github.com/hyprtk/hyprtk-term/wiki) · [editor](https://github.com/hyprtk/hyprtk-editor/wiki) · [calculator](https://github.com/hyprtk/hyprtk-calc/wiki) · [screenshot](https://github.com/hyprtk/hyprtk-shot/wiki) · [recorder](https://github.com/hyprtk/hyprtk-rec/wiki) · [system manager](https://github.com/hyprtk/hyprtk-system-manager/wiki)
