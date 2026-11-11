# hyprtk-file-manager

A fast, keyboard-first file manager for the hyprtk desktop: Qt 6 QML
(Quickshell) on the front, a Python backend behind it. Clean like Nautilus,
with the power of Dolphin and Yazi one shortcut away. It follows the suite's
live pywal theme and ships as the default `Super+F` / `inode/directory` handler.

**Current version: 1.6.1** · GPL-3.0 · [Source](https://github.com/hyprtk/hyprtk-file-manager)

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
