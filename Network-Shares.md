# Network Shares

hyprtk-file-manager discovers and mounts LAN storage through GVfs (Gio).

## Discovery

Open the Network section and press the scan control (the network refreshes
automatically when the window opens). Discovery probes the local `/24` on TCP
ports 445/139 (SMB), 2049 (NFS) and 548 (AFP), and uses Avahi/mDNS when
`avahi-browse` is installed. Hosts are grouped with a service label.

## Connecting

1. Click a host. For SMB it lists shares through GVfs, asking for credentials
   when needed.
2. A host with shares shows a caret and expands/collapses on click.
3. Click a share to mount and open it.

Share mounts use real share URIs: `smb://host/share` or `nfs://host/export`.
Credentials are saved to the keyring (`PasswordSave.PERMANENTLY`), so later
clicks resolve silently. SMB needs `gvfs`/`smbclient`; NFS export listing needs
`showmount` (nfs-utils).

## Places

Shares and folders inside a mount can be added to Places (right-click →
**Add to Places**). GTK bookmarks support `smb://` and `nfs://` URIs and
reconnect on click. Inside a GVfs mount, the original URI is stored rather than
the raw fuse path.

## Troubleshooting network

| Symptom | Fix |
|---|---|
| No hosts listed | Check the LAN and ports; install `avahi-browse`; rescan |
| "No shares found" | Check credentials/permissions; SMB needs GVfs, NFS needs `showmount` and exports |
| Password asked every time | Unlock the keyring so credentials can be stored |
| Share will not mount | Never mount the server root; shares are mounted individually |
| NFS hosts list no exports | Install `nfs-utils` (`showmount`) |
