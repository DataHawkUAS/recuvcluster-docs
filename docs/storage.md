# Directories & storage

| Location | Available on | Quota | Who can see what |
|---|---|---|---|
| `/home/identikey/` | monsoon, zephyr | 1 TB by default on monsoon; 256 GB on zephyr | Private to you |
| `/home/RECUVARCHIVES/` | monsoon only | Counts toward your monsoon quota | Everyone can add; only you can change or delete your own files |
| `/home/recuvbackup/identikey/` | monsoon, zephyr (and your own computer) | 250 GB | Private to you |
| `/home/recuvbackup/Public/` | monsoon, zephyr | — | Everyone can read, add, change, and delete; **periodically cleaned out** |
| `/database/` | monsoon, zephyr (separate copies) | Project files count toward their owner's quota | Project folders: project members only. Reference data: everyone can read |
| `/opt/` | monsoon, zephyr | — | Installed software (read-only for users) |

```mermaid
graph LR
    subgraph monsoon["recuvmonsoon"]
        mh["/home/identikey/"]
        mb["/home/recuvbackup/identikey/"]
        mp["/home/recuvbackup/Public/"]
        ma["/home/RECUVARCHIVES/"]
        md["/database/"]
    end
    subgraph nas["recuvbackup (NAS)"]
        nb["identikey/ (private)"]
        np["Public/"]
    end
    subgraph zephyr["recuvzephyr"]
        zh["/home/identikey/"]
        zb["/home/recuvbackup/identikey/"]
        zp["/home/recuvbackup/Public/"]
        zd["/database/"]
    end
    mh <--> mb
    zh <--> zb
    mb <--> nb <--> zb
    mp <--> np <--> zp
```

## Home directory

When you log in to either machine you start in `/home/identikey/`. Your home directory is private: other users
can't see, open, or change anything in it.

!!! warning "recuvzephyr home directories are not protected against disk failure"
    On recuvzephyr, `/home` is spread across several disks with no redundancy and no backup. If one disk fails,
    everything in `/home` on recuvzephyr may be lost. Treat it as space for testing only, and keep anything
    important on recuvmonsoon or in your [backup folder](#personal-backup-folder-homerecuvbackupidentikey).

### Disk quotas

Each user has a disk quota on recuvmonsoon (1 TB by default) and recuvzephyr (256 GB). If you need more space,
see [Contact & support](contact.md). To check your quota and current usage:

```bash
quota -s
```

For how to read the output, and how to check your backup folder's space, see the [FAQ](faq.md#storage).

On both machines each quota has two levels:

- **Soft limit:** you may go over it for up to **7 days** (the grace period).
- **Hard limit:** you can never go over it. Once you reach it, or the grace period runs out while you're over the
  soft limit, you can't write any new data until you delete some.

!!! tip
    If a job suddenly fails with "Disk quota exceeded", run `quota -s`. Your grace period may have run out.

## Data archive: `/home/RECUVARCHIVES/`

The archive is the long-term home for the labs' finished datasets, results, scripts, and documents. It exists only on
recuvmonsoon. Everyone can read it, but only you can change or delete what you added. Files in the archive count
toward your recuvmonsoon disk quota.

See **[Data archive](archive.md)** for what belongs there, how it's organized, and how to archive your work.

## Personal backup folder: `/home/recuvbackup/identikey/`

Each user has a private, password-protected folder on the recuvbackup NAS with a 250 GB quota. It is mounted on
**both** machines, so it's also a handy bridge for moving a few small files between recuvmonsoon and recuvzephyr.
To copy data in or out of it, use a Slurm transfer job (see [Moving data](transfers.md#to-and-from-your-backup-folder)).

- **On recuvmonsoon or recuvzephyr:** no password needed. You're given access to your own folder automatically when you log in.
- **On your own computer** (while on the CU network): mount the folder over Samba (SMB) and enter your folder's password.
  Your password is stored in the hidden file `/home/identikey/.smbcredentials`. See
  [Moving data](transfers.md#your-computer-and-your-backup-folder-smb) for Windows, macOS, and Linux instructions.

!!! warning "The backup NAS keeps only one copy"
    The NAS doesn't use RAID, so if one of its disks fails, the files on it are lost. Your backup folder protects
    you if you lose files on recuvmonsoon or recuvzephyr, but it shouldn't be the only place you keep irreplaceable
    data.

### Cloud access

You can also reach your backup folder through MyCloud. New users receive an invite from `noreply@mycloud.com` to
create an account; after that, use the MyCloud mobile app or [mycloud.com](https://www.mycloud.com).

## Shared folders

### `/home/recuvbackup/Public/`

A shared drop box on the NAS, mounted on both machines, for quickly passing files to other users. It's the same
folder on both machines, so it's also a quick way to move a file between recuvmonsoon and recuvzephyr.

!!! danger "Never store critical data here"
    **Every user can read, change, and delete every file** in this folder (you can't limit access to specific
    people), and the folder is cleaned out periodically. Copy what you need out of it, and keep the original
    somewhere safe.

### `/database/`: shared project space

`/database/` is where users **share data for group projects**. If two or more people work on a common project or
dataset, keep one copy here, in a project folder that only the project members can use, instead of each person
making their own copy.

It also holds shared reference data that the admins maintain for everyone to read, such as the WRF geography data
(`/database/WPS_GEOG`) and MPAS static data and meshes (`/database/mpas_static`, `/database/MPAS_Meshes`).

!!! note "Each machine has its own `/database/`"
    recuvmonsoon and recuvzephyr each have a separate `/database/` folder. Files you put in one don't appear in the
    other. Copy what you need to each machine, for example a small test sample on recuvzephyr.

#### Getting a project folder

1. **Ask for a project group.** Send the following via [Contact & support](contact.md):
    - a short project name (for example `windfarm`)
    - the IdentiKeys of everyone on the project
    - which machines you need it on (recuvmonsoon, recuvzephyr, or both)
    - roughly how much data you expect
2. **The admin sets it up.** You'll get a project group and a folder, `/database/<project>/`, that only project
   members can open.
3. **Log out and log back in.** New group memberships only take effect when you log in. Check with:

    ```bash
    groups            # your project group should be listed
    ```

#### Working in a project folder

So that your teammates can read and change the files you create, add this line to the end of your `~/.bashrc`, then
log out and back in:

```bash
umask 002
```

New files and folders you create are then writable by your project group. (Your home directory stays private: it's
protected by its own permissions.)

Files in a project folder count toward the [quota](#disk-quotas) of whoever owns them, usually the person who created
them. If your project needs a lot of space, mention it when you ask for the folder, or ask for a quota increase later.

Files you **copy or move in** from elsewhere keep their old group and permissions. Fix them with:

```bash
chgrp -R <project> /database/<project>/my_files
chmod -R g+rwX /database/<project>/my_files
```

!!! tip
    Keep everything inside your project folder. (You can't create files directly in `/database/` itself.) When a
    project ends, let the admin know so the folder can be archived or removed.

## Software: `/opt/`

All software is installed in `/opt/` on both machines. See [Software](software.md).
