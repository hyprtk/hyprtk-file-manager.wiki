# Settings

Open Settings with the gear at the top of the sidebar, `Ctrl+,`, or the command
palette. Every change applies immediately and is saved automatically. The
dialog shows the running version in its bottom-left corner.

## Available settings

| Setting | Values |
|---|---|
| **View** | List, Grid, Compact |
| **Icon size** | 12–64 px |
| **Sort by** | Name, Size, Modified, Type |
| **Descending order** | on / off |
| **Folders first** | on / off |
| **Show hidden files** | on / off |
| **Dual pane** | on / off |
| **Preview panel** | on / off |
| **Transfers tray** | on / off |
| **Right-click menu** | open the menu editor |

## Right-click menu editor

Choose **Settings → Right-click menu → Edit…** to customise the context menu:

- Toggle any item on or off with its switch.
- Move an item up or down with the arrow buttons.
- **Reset** restores the default order and shows every item.
- **Done** closes the editor.

The layout applies to both the file menu and the blank-area menu. Items keep
their dynamic enable state: for example, *Open With…* is only active for a
single file, and *Empty Trash…* only inside Trash.

## Where settings live

The backend stores configuration and session data under the XDG directories:

| Data | Path |
|---|---|
| Configuration | `${XDG_CONFIG_HOME:-~/.config}/hyprtk-file-manager/config.json` |
| Session | `${XDG_STATE_HOME:-~/.local/state}/hyprtk-file-manager/session.json` |
| Undo journal | `${XDG_STATE_HOME:-~/.local/state}/hyprtk-file-manager/journal.json` |
| Thumbnails | `${XDG_CACHE_HOME:-~/.cache}/hyprtk-file-manager/thumbs/` |
