# Moving data

This page shows how to move data in every direction: between your computer and the cluster, between recuvmonsoon
and recuvzephyr, and in and out of your backup folder on recuvbackup.

!!! danger "Run every transfer on the cluster as a Slurm job"
    A copy that runs on recuvmonsoon or recuvzephyr is a job like any other, so **always submit it through Slurm**
    (see [Running jobs](slurm.md)). Never start `rsync`, `scp`, or `cp` of real data directly on the command line.
    A copy needs only **one CPU**, so ask for exactly that (the [transfer job template](#the-transfer-job-template)
    below does).

    The only transfers that aren't Slurm jobs are the ones you run **on your own computer** (cases ① and ④ below),
    because they don't run on the cluster.

## Which method to use

```mermaid
flowchart LR
    you(["<span style='color:#ffffff'>💻 <b>Your computer</b><br/>campus or CU VPN</span>"])
    subgraph cluster["⚡ RECUV cluster"]
        direction TB
        monsoon["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>/home/identikey/</span>"]
        zephyr["<span style='color:#ffffff'>🧪 <b>recuvzephyr</b><br/>/home/identikey/</span>"]
        monsoon <-->|"② rsync over ssh<br/>job on monsoon"| zephyr
    end
    backup["<span style='color:#212121'>💾 <b>recuvbackup</b><br/>your backup folder</span>"]

    you <-->|"① sftp · scp · rsync<br/>run on your computer"| cluster
    cluster <-->|"③ rsync<br/>job on either machine"| backup
    you <-.->|"④ SMB mount, on your computer"| backup

    classDef compute fill:#3f51b5,stroke:#1a237e,stroke-width:2px
    classDef test fill:#00897b,stroke:#004d40,stroke-width:2px
    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    class monsoon compute
    class zephyr test
    class backup storage
    class you user
    style cluster fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
    linkStyle default stroke-width:3px
```

| Case | From ↔ to | How | Slurm job? |
|---|---|---|---|
| [①](#your-computer-and-the-cluster) | Your computer ↔ recuvmonsoon or recuvzephyr | `sftp`, `scp`, `rsync`, or a graphical SFTP program, run on your computer | No (runs on your computer) |
| [②](#between-recuvmonsoon-and-recuvzephyr) | recuvmonsoon ↔ recuvzephyr | `rsync` over SSH | **Yes**, submitted on recuvmonsoon |
| [③](#to-and-from-your-backup-folder) | recuvmonsoon or recuvzephyr ↔ your backup folder | `rsync` into `/home/recuvbackup/identikey/` | **Yes** |
| [④](#your-computer-and-your-backup-folder-smb) | Your computer ↔ your backup folder | Mount the folder over SMB | No (runs on your computer) |

!!! tip "Moving data into the archive on recuvmonsoon"
    Your home directory and `/home/RECUVARCHIVES/` are on the same disk, so `mv` moves data into the archive
    instantly, with no copying. See [Data archive](archive.md#3-move-or-copy-your-data-in).

## How long will it take?

All the machines are connected at **1 Gbps** (see [Hardware specifications](specs.md#network)). At that speed, the
rule of thumb is:

> **About 2.5 hours per TB** (about 15 minutes per 100 GB).

1 Gbps is at most 125 MB/s, so 1 TB takes a little over 2 hours at the very best. Real transfers never quite reach
the maximum, and several things slow them down further:

- **Many small files.** Each file has a fixed overhead, so thousands of small files copy much more slowly than one
  large file of the same total size. If you can, pack them into a `tar` archive first (as a Slurm job).
- **Other transfers at the same time.** The network links are shared, so two transfers at once each run at roughly
  half speed.
- **The NAS and the disks** at either end can be slower than the network.
- **Your own connection.** Wi-Fi and the VPN are usually much slower than 1 Gbps, so case ① and ④ transfers from
  your computer take longer than this table suggests.

When you set `--time` for a transfer job, **ask for about twice the rule-of-thumb estimate**:

| Data size | Rule of thumb at 1 Gbps | Ask Slurm for (`--time`) |
|---|---|---|
| 100 GB | ~15 min | `00:30:00` |
| 500 GB | ~1 h 15 min | `02:30:00` |
| 1 TB | ~2.5 h | `05:00:00` |
| 5 TB | ~12.5 h | `1-01:00:00` (25 h) |
| 10 TB | ~25 h | `2-02:00:00` (50 h) |

Remember the time limits: **3 days** on recuvmonsoon's `main` queue (about 14 TB per job with this margin) and
**12 hours** on recuvzephyr's `debug` queue (about 2 TB). That's one reason to submit monsoon ↔ zephyr transfers on
recuvmonsoon.

!!! tip "If a transfer runs out of time, just submit it again"
    `rsync` skips files that have already arrived and, with `--partial`, picks up a half-copied file where it left
    off. Resubmitting the same job carries on from where the last one stopped.

!!! note "Planning a very large transfer?"
    Post in **#general** on Slack before you start a multi-TB transfer or a series of them, since it slows down
    everyone else's transfers. See [Sharing the machine when it's busy](slurm.md#sharing-the-machine-when-its-busy).

## The transfer job template

Every transfer on the cluster uses the same job script. Save it as `transfer.sh`, change `SRC`, `DEST`, and
`--time`, then submit it with `sbatch transfer.sh`.

```bash
#!/bin/bash
#SBATCH --job-name=transfer
#SBATCH --partition=main          # use "debug" on recuvzephyr
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1         # a copy only needs one CPU
#SBATCH --mem=4G
#SBATCH --time=05:00:00           # about 2.5 h per TB, doubled (see the table above)
#SBATCH --output=%x-%j.out        # job name and job ID

SRC=/home/$USER/my_results/
DEST=/home/recuvbackup/$USER/my_results/

rsync -av --partial --stats "$SRC" "$DEST"
```

- **Trailing slashes matter.** `my_results/` (with the slash) copies the folder's *contents* into `DEST`. Keep a
  slash at the end of both `SRC` and `DEST`, as in the examples on this page.
- **Check that it worked.** When the job finishes, `sacct -j <jobid>` should show `COMPLETED`, and the end of
  `transfer-<jobid>.out` shows a summary of what was copied. `-v` lists every file it copied.
- **Copy, check, then delete.** `rsync` copies and never deletes the original. Only remove the source after you've
  checked the copy.

## ① Your computer and the cluster { #your-computer-and-the-cluster }

These transfers run on **your computer**, so they aren't Slurm jobs. Connect to the CU network (on campus, or
through the CU VPN) first.

```mermaid
flowchart TB
    subgraph dirA["⬆️ Upload · run on your computer"]
        direction TB
        s1(["<span style='color:#ffffff'>💻 <b>Your computer</b><br/>~/my_data/</span>"])
        c1["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -avP my_data/ \<br/>identikey@recuvmonsoon.int.colorado.edu:~/my_data/</span>"]
        d1["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>~/my_data/</span>"]
        s1 --> c1 --> d1
    end
    subgraph dirB["⬇️ Download · run on your computer"]
        direction TB
        s2["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>~/my_data/</span>"]
        c2["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -avP \<br/>identikey@recuvmonsoon.int.colorado.edu:~/my_data/ \<br/>my_data/</span>"]
        d2(["<span style='color:#ffffff'>💻 <b>Your computer</b><br/>~/my_data/</span>"])
        s2 --> c2 --> d2
    end
    dirA ~~~ dirB

    classDef compute fill:#3f51b5,stroke:#1a237e,stroke-width:2px
    classDef test fill:#00897b,stroke:#004d40,stroke-width:2px
    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    classDef cmd fill:#263238,stroke:#90a4ae,stroke-width:1px
    linkStyle default stroke-width:3px
    class s1 user
    class d1 compute
    class c1 cmd
    class s2 compute
    class d2 user
    class c2 cmd
    style dirA fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
    style dirB fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
```

Run these in a terminal **on your computer** (replace `identikey` with yours, and use `recuvzephyr` in place of
`recuvmonsoon` for the test workstation):

```bash
# Upload a folder to the cluster (only copies what changed, and can resume)
rsync -avP my_data/ identikey@recuvmonsoon.int.colorado.edu:~/my_data/

# Download a folder from the cluster
rsync -avP identikey@recuvmonsoon.int.colorado.edu:~/my_data/ my_data/

# Single files: scp works too
scp results.csv identikey@recuvmonsoon.int.colorado.edu:~/
```

`rsync` comes with macOS and Linux. On Windows, use `scp` and `sftp` (built into Windows 10 and 11), or a graphical
program. For graphical programs (WinSCP, Cyberduck, FileZilla) and the IP-address alternative, see
[Logging in → Transferring files](login.md#transferring-files).

## ② Between recuvmonsoon and recuvzephyr { #between-recuvmonsoon-and-recuvzephyr }

Use `rsync` over SSH, as a Slurm job **submitted on recuvmonsoon**. The same job can push data to recuvzephyr or pull
data from it. Running it on recuvmonsoon gives you its 3-day time limit instead of recuvzephyr's 12 hours.

```mermaid
flowchart TB
    subgraph dirA["⬆️ Push · Slurm job on recuvmonsoon"]
        direction TB
        s1["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>/home/identikey/my_results/</span>"]
        c1["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -av --partial --stats \<br/>/home/$USER/my_results/ \<br/>$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_results/</span>"]
        d1["<span style='color:#ffffff'>🧪 <b>recuvzephyr</b><br/>/home/identikey/my_results/</span>"]
        s1 --> c1 --> d1
    end
    subgraph dirB["⬇️ Pull · Slurm job on recuvmonsoon"]
        direction TB
        s2["<span style='color:#ffffff'>🧪 <b>recuvzephyr</b><br/>/home/identikey/my_results/</span>"]
        c2["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -av --partial --stats \<br/>$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_results/ \<br/>/home/$USER/my_results/</span>"]
        d2["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>/home/identikey/my_results/</span>"]
        s2 --> c2 --> d2
    end
    dirA ~~~ dirB

    classDef compute fill:#3f51b5,stroke:#1a237e,stroke-width:2px
    classDef test fill:#00897b,stroke:#004d40,stroke-width:2px
    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    classDef cmd fill:#263238,stroke:#90a4ae,stroke-width:1px
    linkStyle default stroke-width:3px
    class s1 compute
    class d1 test
    class c1 cmd
    class s2 test
    class d2 compute
    class c2 cmd
    style dirA fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
    style dirB fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
```

### One-time setup: an SSH key from recuvmonsoon to recuvzephyr

A Slurm job can't type your password, so it needs an SSH key to log in to recuvzephyr. Set this up **once**, on
**recuvmonsoon**. These are quick setup commands, not data transfers, so you can run them directly:

```bash
# 1. Create a key. Press Enter at every question, and leave the passphrase empty.
#    If it says the key already exists, answer "n": you already have one.
ssh-keygen -t ed25519

# 2. Copy the key to recuvzephyr. Type "yes" if asked to confirm the host, then your IdentiKey password.
ssh-copy-id $USER@recuvzephyr.int.colorado.edu

# 3. Test it. This should print "recuvzephyr" without asking for a password.
ssh -o BatchMode=yes $USER@recuvzephyr.int.colorado.edu hostname
```

!!! warning "Keep your key private"
    The key in `~/.ssh/` logs in to your recuvzephyr account without a password. Never copy it anywhere or share it,
    and don't change the permissions `ssh-keygen` gave it.

### The job

Use the [transfer job template](#the-transfer-job-template) on recuvmonsoon, with one of these `SRC`/`DEST` pairs:

=== "recuvmonsoon → recuvzephyr (push)"

    ```bash
    SRC=/home/$USER/my_results/
    DEST=$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_results/
    ```

=== "recuvzephyr → recuvmonsoon (pull)"

    ```bash
    SRC=$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_results/
    DEST=/home/$USER/my_results/
    ```

!!! tip "Small files: use the backup folder as a bridge"
    Your backup folder appears on both machines, so for a few small files you can copy them into it with a case ③
    job on one machine, and they're available on the other. It counts against your 250 GB backup quota, so use case
    ② for anything large.

## ③ To and from your backup folder { #to-and-from-your-backup-folder }

Your backup folder on the NAS is mounted at `/home/recuvbackup/identikey/` on **both** machines, so a copy to or from
it is a local `rsync`. The data still travels over the network to the NAS, so it takes as long as the
[table above](#how-long-will-it-take) says. Submit the job on the machine that holds the data.

```mermaid
flowchart TB
    subgraph dirA["⬆️ Back up · Slurm job on the machine with the data"]
        direction TB
        s1["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b> or 🧪 <b>recuvzephyr</b><br/>/home/identikey/my_results/</span>"]
        c1["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -av --partial --stats \<br/>/home/$USER/my_results/ \<br/>/home/recuvbackup/$USER/my_results/</span>"]
        d1["<span style='color:#212121'>💾 <b>recuvbackup</b><br/>/home/recuvbackup/identikey/my_results/</span>"]
        s1 --> c1 --> d1
    end
    subgraph dirB["⬇️ Restore · Slurm job on the machine that needs the data"]
        direction TB
        s2["<span style='color:#212121'>💾 <b>recuvbackup</b><br/>/home/recuvbackup/identikey/my_results/</span>"]
        c2["<span style='font-family:monospace;white-space:nowrap;display:block;text-align:left;color:#eceff1'>rsync -av --partial --stats \<br/>/home/recuvbackup/$USER/my_results/ \<br/>/home/$USER/my_results/</span>"]
        d2["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b> or 🧪 <b>recuvzephyr</b><br/>/home/identikey/my_results/</span>"]
        s2 --> c2 --> d2
    end
    dirA ~~~ dirB

    classDef compute fill:#3f51b5,stroke:#1a237e,stroke-width:2px
    classDef test fill:#00897b,stroke:#004d40,stroke-width:2px
    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    classDef cmd fill:#263238,stroke:#90a4ae,stroke-width:1px
    linkStyle default stroke-width:3px
    class s1 compute
    class d1 storage
    class c1 cmd
    class s2 storage
    class d2 compute
    class c2 cmd
    style dirA fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
    style dirB fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
```

Use the [transfer job template](#the-transfer-job-template) with one of these pairs (on recuvzephyr, also change
`--partition` to `debug`):

=== "Back up (cluster → backup folder)"

    ```bash
    SRC=/home/$USER/my_results/
    DEST=/home/recuvbackup/$USER/my_results/
    ```

=== "Restore (backup folder → cluster)"

    ```bash
    SRC=/home/recuvbackup/$USER/my_results/
    DEST=/home/$USER/my_results/
    ```

!!! warning "Check your space first"
    Your backup folder has a **250 GB** quota. Check how much is free with `df -h /home/recuvbackup/$USER` before you
    submit the job. See [Directories & storage](storage.md#personal-backup-folder-homerecuvbackupidentikey).

## ④ Your computer and your backup folder (SMB) { #your-computer-and-your-backup-folder-smb }

You can open your backup folder on your own computer like a network drive, then drag and drop files. Connect to the
CU network (on campus, or through the CU VPN) first.

```mermaid
flowchart TB
    you(["<span style='color:#ffffff'>💻 <b>Your computer</b><br/>File Explorer · Finder · Files</span>"])
    addr["<span style='font-family:monospace;white-space:nowrap;color:#eceff1'>Windows: \\recuvbackup.int.colorado.edu\identikey<br/>macOS, Linux: smb://recuvbackup.int.colorado.edu/identikey</span>"]
    backup["<span style='color:#212121'>💾 <b>recuvbackup</b><br/>your backup folder</span>"]
    you <--> addr <--> backup

    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    classDef cmd fill:#263238,stroke:#90a4ae,stroke-width:1px
    class backup storage
    class you user
    class addr cmd
    linkStyle default stroke-width:3px
```

### What you need

Log in to recuvmonsoon or recuvzephyr and run:

```bash
ls /home/recuvbackup/$USER > /dev/null              # wakes up the mount
findmnt -no SOURCE /home/recuvbackup/$USER | tail -1 # your share's address
cat ~/.smbcredentials                               # your user name and password for the NAS
```

The first command prints nothing. The second prints your share's address, for example `//172.25.20.24/identikey`:
the part after the last `/` is your **share name** (usually your IdentiKey). The third prints the `username=` and
`password=` to use below. Keep the password to yourself.

You can use the NAS's hostname, `recuvbackup.int.colorado.edu`, or its IP address, `172.25.20.24`. In the
instructions below, replace `identikey` with your share name.

### Connect

=== "Windows"

    1. Open **File Explorer** and select **This PC**.
    2. Choose **Map network drive** (on Windows 11, it's under the **⋯** menu in the toolbar).
    3. Pick a drive letter, and in **Folder** enter:

        ```text
        \\recuvbackup.int.colorado.edu\identikey
        ```

    4. Tick **Connect using different credentials** (and **Reconnect at sign-in** if you want it every time), then
       select **Finish**.
    5. Enter the user name and password from `~/.smbcredentials`.

    The folder appears under **This PC** with the drive letter you chose. To disconnect, right-click it and choose
    **Disconnect**.

=== "macOS"

    1. In **Finder**, choose **Go → Connect to Server…** (or press ⌘K).
    2. Enter the address and select **Connect**:

        ```text
        smb://recuvbackup.int.colorado.edu/identikey
        ```

    3. Choose **Registered User**, and enter the user name and password from `~/.smbcredentials`. Tick
       **Remember this password in my keychain** if you want.

    The folder opens in Finder and appears under **Locations** in the sidebar. To disconnect, select the eject
    button next to it.

=== "Linux"

    **With the file manager** (GNOME Files; other desktops are similar):

    1. Open **Files**, select **Other Locations**, and in **Connect to Server** enter:

        ```text
        smb://recuvbackup.int.colorado.edu/identikey
        ```

    2. Choose **Registered User**, and enter the user name and password from `~/.smbcredentials`. Leave **Domain**
       as it is.

    **From a terminal** (on your own computer, where you're allowed to use `sudo`):

    ```bash
    sudo apt install cifs-utils          # Fedora: sudo dnf install cifs-utils
    mkdir -p ~/recuvbackup
    sudo mount -t cifs //recuvbackup.int.colorado.edu/identikey ~/recuvbackup \
        -o username=identikey,uid=$(id -u),gid=$(id -g),vers=3.1.1
    # enter the password from ~/.smbcredentials when asked

    sudo umount ~/recuvbackup            # disconnect when you're done
    ```

!!! note "Other ways in"
    You can also reach your backup folder through MyCloud, from the app or [mycloud.com](https://www.mycloud.com).
    See [Directories & storage](storage.md#cloud-access).
