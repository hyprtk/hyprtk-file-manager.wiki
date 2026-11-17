# Installation

This page applies to hyprtk-file-manager 1.8.7. The same instructions ship in
the repository's `INSTALL.md`.

## Requirements

### Required

| Component | Purpose |
|---|---|
| **Quickshell** (`qs`) | Qt 6 QML runtime |
| **Python 3.10+** | backend |
| **PyGObject** | network shares and GVfs |
| **GIO** (`gio`) | trash and GVfs mounts |
| **UDisks2** | device mount/eject |

The installer checks only `qs` and `python3`. The app still starts without the
rest, but trash, devices and network features will report errors.

### Optional

| Tool | Enables |
|---|---|
| `rg` (ripgrep) | recursive content search |
| `smbclient` | SMB share listing fallback |
| `showmount` (nfs-utils) | NFS export listing |
| `avahi-browse` | mDNS discovery |
| `vipsthumbnail` (libvips) | fast image thumbnails |
| `ffmpeg` | video thumbnails |
| `pdftoppm` (poppler) | PDF thumbnails |
| `xdg-open` | open files in their default app |
| `pkexec` | Open as Root |
| a terminal | Open Terminal Here: `alacritty`, `kitty`, `foot`, `wezterm`, or `$TERMINAL` |

Set `QT_QPA_PLATFORMTHEME=gtk3` so Qt uses the icon theme; the launcher does
this automatically.

## Per-distro dependencies

### Arch

```sh
sudo pacman -S --needed python python-gobject gvfs gvfs-smb gvfs-nfs udisks2 xdg-utils
# optional
sudo pacman -S --needed ripgrep samba nfs-utils avahi libvips ffmpeg poppler
```

### Debian / Ubuntu

```sh
sudo apt install python3 python3-gi gvfs-backends udisks2 xdg-utils
# optional
sudo apt install ripgrep smbclient nfs-common avahi-utils libvips-tools ffmpeg poppler-utils
```

### Fedora

```sh
sudo dnf install python3 python3-gobject gvfs gvfs-smb gvfs-nfs udisks2 xdg-utils
# optional
sudo dnf install ripgrep samba-client nfs-utils avahi-tools vips-tools ffmpeg poppler-utils
```

### openSUSE

```sh
sudo zypper install python3 python3-gobject gvfs gvfs-backends udisks2 xdg-utils
# optional
sudo zypper install ripgrep samba nfs-client avahi libvips-tools ffmpeg poppler-tools
```

### Void

```sh
sudo xbps-install -S python3 python3-gobject gvfs gvfs-smb udisks2 xdg-utils
# optional
sudo xbps-install -S ripgrep samba nfs-utils avahi libvips ffmpeg poppler
```

### Alpine

```sh
sudo apk add python3 py3-gobject3 gvfs udisks2 xdg-utils
# optional
sudo apk add ripgrep samba-client nfs-utils avahi-tools vips-tools ffmpeg poppler-utils
```

Install Quickshell from your distribution or its upstream build if `qs` is not
already available.

## Install methods

### Standalone

```sh
./install.sh              # install
./install.sh --uninstall  # remove
HYPRTK_DRYRUN=1 ./install.sh   # report only
```

Installed layout:

| Path | Content |
|---|---|
| `~/.local/share/hyprtk-file-manager/` | application tree |
| `~/.local/bin/hyprtk-fm` | launcher symlink |
| `~/.local/share/applications/hyprtk-file-manager.desktop` | Files entry |
| `~/.local/state/hyprtk-file-manager/` | session and undo journal (runtime) |
| `~/.cache/hyprtk-file-manager/thumbs/` | thumbnail cache (runtime) |

Keep `~/.local/bin` on `PATH`.

### hyprtk suite

```sh
cd hyprtk-merged
./1-install.sh
```

The suite installs config-manager and the bar, then the file manager. It exports
`FILEMANAGER=hyprtk-fm`, makes it the XDG `inode/directory` handler, binds
`Super+F`, and keeps Thunar as a fallback.

### Bar-only install

The bar installer provisions its vendored copy of the file manager (app,
`hyprtk-fm`, Files entry). It does not add the system dependencies above, so
install those for full device/network support.

## Make it the default

```sh
xdg-mime default hyprtk-file-manager.desktop inode/directory
```

Add `hyprtk-fm` to your Hyprland binds and bar quick links as desired.

## Verify

```sh
hyprtk-fm version
hyprtk-fm places
hyprtk-fm ~/Downloads
```
