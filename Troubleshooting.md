# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `qs (Quickshell) is required` | Install Quickshell so `qs` is on `PATH`, then rerun `./install.sh` |
| Icons are placeholders | Qt has no icon theme; set `QT_QPA_PLATFORMTHEME=gtk3` (the launcher does) |
| Folder colors missing | Papirus colors full-color folders at 22px+; the app requests 64px sources, so check the theme name (`gsettings get org.gnome.desktop.interface icon-theme`) |
| Trash says the location is not supported | `gio trash` refuses system-internal mounts; delete permanently there |
| Network shows no hosts | Check LAN ports and `avahi-browse`; rescan the Network header |
| Password dialog loops | Unlock the keyring; credentials use `PasswordSave.PERMANENTLY` |
| Unmount/eject does nothing | `udisks2` missing or polkit refused; eject is unmount-only by design |
| No thumbnails | Install `libvips` (`vipsthumbnail`), `ffmpeg`, `poppler` (`pdftoppm`) |
| Open terminal fails | No supported terminal; install one or export `TERMINAL=...` |
| Open as Root does nothing | `pkexec` or a polkit agent is missing |
| Window closed but process stays | Quit with `Ctrl+Q`; closing via the compositor can leave `qs` alive |
| Keys stop working after a dialog | Focus the pane and retry; hidden inputs reclaim focus for the active pane |
| Settings dialog is taller than the window | Enlarge the window or close it; the dialog is sized for the default window height |

Logs: run `qs -p /path/to/hyprtk-file-manager` from a terminal to see QML and
backend messages, or inspect `/run/user/$UID/quickshell/by-id/*/log.qslog`.
