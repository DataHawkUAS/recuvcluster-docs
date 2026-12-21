# Logging in

## Network access

You must be on the CU network to reach the cluster: either on campus (`ucbwireless` or a wired connection) or,
from anywhere else, through the CU VPN. OIT's [VPN page](https://oit.colorado.edu/services/network-internet-services/vpn)
explains how to install the VPN client (Cisco Secure Client) and connect.

## SSH

Your username is **always your IdentiKey**. Replace `identikey` below with your own:

```bash
ssh identikey@recuvmonsoon.int.colorado.edu
ssh identikey@recuvzephyr.int.colorado.edu
```

### Alternative: log in with the IP address

Sometimes the hostname doesn't work: for example, `ssh` says *Could not resolve hostname*, or it waits and times
out. If that happens, use the machine's IP address instead. It works exactly the same way:

| Machine | Hostname | IP address |
|---|---|---|
| recuvmonsoon | `recuvmonsoon.int.colorado.edu` | `172.25.20.21` |
| recuvzephyr | `recuvzephyr.int.colorado.edu` | `172.25.20.23` |

```bash
ssh identikey@172.25.20.21       # recuvmonsoon
ssh identikey@172.25.20.23       # recuvzephyr
```

You still need to be on the CU network or VPN.

## Transferring files

Use `sftp`, `scp`, or `rsync` from your own computer. Hostnames and IP addresses both work, so use whichever
connects for you.

```bash
# Interactive file transfer (type "put file" to upload, "get file" to download)
sftp identikey@recuvmonsoon.int.colorado.edu
sftp identikey@172.25.20.21                       # same, using the IP address

# Copy a file to your home directory on recuvmonsoon
scp results.csv identikey@recuvmonsoon.int.colorado.edu:~/

# Copy a folder from recuvmonsoon to your computer
scp -r identikey@172.25.20.21:~/my_project ./

# Sync a large folder (only copies what changed, and can resume)
rsync -avP my_data/ identikey@recuvmonsoon.int.colorado.edu:~/my_data/
```

Prefer a graphical program? [WinSCP](https://winscp.net/) (Windows), [Cyberduck](https://cyberduck.io/) (macOS and
Windows), and [FileZilla](https://filezilla-project.org/) (all systems) all work. Choose the **SFTP** protocol, and
enter the hostname or IP address, your IdentiKey, and your password.

!!! tip "Moving files between recuvmonsoon and recuvzephyr"
    You don't need `sftp` for this. Your backup folder, `/home/recuvbackup/identikey/`, appears on both machines,
    so copy files into it on one machine and they're available on the other. See
    [Directories & storage](storage.md#personal-backup-folder-homerecuvbackupidentikey).
