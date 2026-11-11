# Usage

## Opening

```sh
hyprtk-fm              # start at $HOME
hyprtk-fm ~/Downloads  # start at a path
```

| Variable | Meaning |
|---|---|
| `HYPRTK_FM_START` | initial directory (default `$HOME`) |
| `HYPRTK_FM_VIEW` | `list`, `grid` or `compact` |
| `HYPRTK_FM_DUAL` | `1` starts with dual pane |

## Views

Use the toolbar button, the settings dialog or `Ctrl+,` to choose:

- **List** — details rows (name, size, modified)
- **Grid** — large icons
- **Compact** — dense icon rows

Sorting supports name, size, modified and type, ascending or descending, with
folders-first optional. Hidden files toggle with `Ctrl+H`.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+L` | edit path |
| `Backspace` | go up |
| `Alt+Left` / `Alt+Right` | back / forward |
| `F5` | reload |
| `Ctrl+H` | toggle hidden files |
| `Ctrl+T` / `Ctrl+W` | new / close tab |
| `Tab` | switch active pane (dual pane) |
| `Up`/`Down`, `Home`/`End` | move cursor |
| `Return` | open |
| `Space` | toggle preview (Quick Look) |
| `Ctrl+Space` | toggle selection |
| `Ctrl+A` | select all |
| `Ctrl+F` | instant filter |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | copy / cut / paste |
| `F2` | rename |
| `Ctrl+Shift+N` / `Ctrl+Alt+N` | new folder / new file |
| `Ctrl+Shift+E` | empty trash (in Trash) |
| `Ctrl+Z` / `Ctrl+Shift+Z` | undo / redo |
| `Alt+Return` | properties |
| `Ctrl+Shift+F` | recursive search |
| `Ctrl+K` | command palette |
| `Ctrl+,` | settings |
| `Ctrl+J` | toggle transfers tray |
| `Ctrl+Q` | quit |
| `Escape` | close dialog / cancel edit |

Sidebar navigation sits above Places: back, forward, up, home and settings.

## File operations

Copy, cut, paste, rename, new folder/file, trash and permanent delete all work
from the context menu or shortcuts.

- **Conflicts** offer replace, skip, keep both, or apply-to-all.
- **Task queue** shows progress, supports cancel and reports partial failures.
- **Undo/redo** covers move, copy, trash and rename, persisted in the journal.
- **Batch rename** supports find/replace, numbering, prefix/suffix, case and a
  live preview.

## Context menu

Right-click a file, folder or empty area. The menu is fully editable in
[Settings](Settings): toggle items and reorder them; the same ordering applies to both
file and blank-area menus.

**Open With…** lists every application registered for the file's content type —
the default app first, then recommended apps, then the rest. Pick with the mouse
or arrow keys and `Return`. The system default is not changed.

## Search

- `Ctrl+F` filters the current folder by name as you type.
- `Ctrl+Shift+F` searches recursively: names always, file contents when
  `ripgrep` is installed.
- `Ctrl+K` opens the command palette with every action.

## Previews and inspection

`Space` toggles Quick Look: images, video, PDF, text/code and metadata. The
preview panel can also be enabled in settings. `Alt+Return` opens Properties,
including permissions and checksums.

## Devices and places

Places lists XDG folders, GTK bookmarks and custom entries (share them with
Thunar). Devices come from `lsblk`/UDisks2: click a mounted volume to open it,
or an unmounted one to mount it. External volumes have an eject control; eject
unmounts only and leaves the row in place.

Network browsing is covered in [Network Shares](Network-Shares).
