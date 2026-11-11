# Root and Permissions

## Open as Root

The context menu's **Open as Root** launches a new elevated hyprtk-file-manager
window through `pkexec`. It forwards the Wayland/Qt session, the user's data
directories (so icons resolve), and the pywal theme path, while keeping state
and configuration under `/root`.

An elevated window shows a red banner under the address bar:

> Running as root — file operations affect the whole system

Close it with `Ctrl+Q` like any other window. The old terminal action is still
available as **Open Terminal as Root**.

## Root terminal

**Open Terminal as Root** elevates your configured terminal in the current
folder. It uses `pkexec` plus `$TERMINAL` (or the first supported terminal:
`alacritty`, `kitty`, `foot`, `wezterm`).

## Permissions and checksums

`Alt+Return` opens Properties: size, dates, type, ownership, permissions and
checksums (SHA-256 by default). Mode changes are supported from the dialog.

## Trash vs delete

- **Move to Trash** uses `gio trash`; restore from the Trash place with undo
  support.
- **Delete Permanently…** confirms with a danger dialog and cannot be undone.

System-internal mounts (for example `/tmp`) are refused by `gio trash`; use
permanent delete or move the file instead.
