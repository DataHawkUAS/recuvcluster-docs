# FAQ & troubleshooting

Can't find your answer here? See [Contact & support](contact.md).

## Logging in

??? question "`ssh` says *Could not resolve hostname*, or the connection times out"
    1. Make sure you're on the CU network: on campus, or connected to the
       [CU VPN](https://oit.colorado.edu/services/network-internet-services/vpn).
    2. Try the machine's **IP address** instead of its hostname:

        ```bash
        ssh identikey@172.25.20.21       # recuvmonsoon
        ssh identikey@172.25.20.23       # recuvzephyr
        ```

    The same works for `sftp`, `scp`, and file-transfer programs. See
    [Logging in](login.md#alternative-log-in-with-the-ip-address).

??? question "`ssh` says *Permission denied*"
    - Your username is your **IdentiKey**, in lowercase, for example `abcd1234@...`.
    - Check that you're typing your IdentiKey password. Nothing appears on screen while you type it. That's normal.
    - If you've never logged in before, your account may not have been created yet. Ask via
      [Contact & support](contact.md).

??? question "How do I copy files between my computer and the cluster?"
    Use `sftp`, `scp`, or `rsync`, or a graphical program such as WinSCP, Cyberduck, or FileZilla, run on your
    computer. See [Moving data](transfers.md#your-computer-and-the-cluster).

??? question "How do I copy data between recuvmonsoon and recuvzephyr?"
    Submit an `rsync` transfer job (one CPU) on recuvmonsoon. It needs a one-time SSH key setup. See
    [Moving data](transfers.md#between-recuvmonsoon-and-recuvzephyr).

??? question "How long will my transfer take?"
    About **2.5 hours per TB** over the cluster's 1 Gbps network. Ask Slurm for about twice that. See
    [How long will it take?](transfers.md#how-long-will-it-take)

??? question "How do I move files between recuvmonsoon and recuvzephyr?"
    Copy them into your backup folder, `/home/recuvbackup/identikey/`. It appears on both machines. See
    [Directories & storage](storage.md#personal-backup-folder-homerecuvbackupidentikey).

## Jobs and Slurm

??? question "My job is stuck in the queue (`PD`). Why isn't it starting?"
    Check the **reason** in the last column of:

    ```bash
    squeue -u $USER
    ```

    | Reason | What it means | What to do |
    |---|---|---|
    | `Resources` | The machine is busy; your job is next in line for the resources it needs | Wait, or ask for fewer resources |
    | `Priority` | Other waiting jobs have higher priority | Wait (see [Job priority](slurm.md#job-priority)) |
    | `QOSMaxCpuPerUserLimit` or `QOSMaxMemoryPerUser` | Your running jobs already use your 96-core / 768 GB limit on recuvmonsoon | Wait for your other jobs to finish |
    | `Dependency` | The job is waiting for another job to finish first | Nothing; this is expected |
    | `JobHeldUser` | You (or a command you ran) put the job on hold | `scontrol release <jobid>` |

    To see Slurm's estimate of when it will start: `squeue -u $USER --start`.

    If the queue is full and you have a deadline, see
    [Sharing the machine when it's busy](slurm.md#sharing-the-machine-when-its-busy).

??? question "My job asked for more than 96 cores or 768 GB, and it never starts"
    With the default `main` QoS, a job on recuvmonsoon can't use more than the per-user limit of **96 cores and
    768 GB of memory**, so a job that asks for more waits forever. Cancel it with `scancel <jobid>`, then either:

    - resubmit it with smaller `--ntasks`, `--cpus-per-task`, or `--mem` values, or
    - if you really need more (for example for a large CFD run), ask for access to the **`cfd` QoS**, which allows
      up to 128 cores and 1,000 GB per job for up to 1 day. See [QoS](slurm.md#qos-where-recuvmonsoons-limits-come-from).

??? question "My job ended with `OUT_OF_MEMORY` (or was *killed*)"
    Your job used more memory than it asked for, so Slurm stopped it. Ask for more with `--mem` (for example
    `--mem=32G`). If you didn't set `--mem`, your job got 7.8 GB per CPU.

    To see how much it actually used (on recuvmonsoon):

    ```bash
    sacct -j <jobid> --format=JobID,ReqMem,MaxRSS,State
    ```

    Set `--mem` about 20% above the largest `MaxRSS`. See
    [Your job gets exactly what it asks for](slurm.md#your-job-gets-exactly-what-it-asks-for).

??? question "My multi-threaded program runs slower than on my laptop"
    Your job can only use the cores it requested. If your program starts 16 threads but you asked for 1 CPU, all 16
    share one core. Request the cores your program uses, for example `--cpus-per-task=16`. Many programs need to be
    told how many threads to use, for example `export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK`.

??? question "Which queues and QoS can I use?"
    On recuvmonsoon:

    ```bash
    sacctmgr show assoc where user=$USER format=User,QOS%30,DefaultQOS
    ```

    The `QOS` column lists every QoS you can use. Most users have `main`. To use more of the machine for big runs,
    ask for access to `cfd`. See [Check which queues and QoS you can use](slurm.md#check-which-queues-and-qos-you-can-use).
    recuvzephyr has a single `debug` queue that everyone can use.

??? question "My job ended with `TIMEOUT`"
    It hit its time limit (`--time`). Ask for more time, up to **12 hours** on recuvzephyr and **3 days** on
    recuvmonsoon. If your run needs longer, have your program save checkpoints so that a new job can continue
    where the last one stopped.

??? question "Where is my job's output?"
    In the folder you submitted the job from. Unless you set `--output`, the file is called `slurm-<jobid>.out`.

??? question "How do I use the GPU?"
    Add `--gres=gpu:1` to your job. Each machine has one GPU, so if someone else's job is using it, yours waits.
    See [Requesting resources](slurm.md#requesting-resources).

??? question "Can I just run my script on the command line? It's quick."
    No. **Always run programs through Slurm** (`sbatch` or `srun`), even short ones. For a quick interactive test:

    ```bash
    srun --ntasks=1 --cpus-per-task=4 --mem=8G --time=00:30:00 --pty bash
    ```

    This gives you a shell inside a Slurm job, where you can run your program by hand. Type `exit` when you're
    done.

## Storage

??? question "How much disk space do I have left?"
    **Home directory** (recuvmonsoon or recuvzephyr; run it on each machine):

    ```bash
    quota -s
    ```

    The output looks like this:

    ```text
    Disk quotas for user abcd1234 (uid 1234):
         Filesystem   space   quota   limit   grace   files   quota   limit   grace
    /dev/md127p1       412G    900G   1000G            38814       0       0
    ```

    | Column | Meaning |
    |---|---|
    | `space` | How much you're using now |
    | `quota` | Your **soft** limit. You can go over it for up to 7 days |
    | `limit` | Your **hard** limit. You can never go over it |
    | `grace` | Only shown when you're over the soft limit: the time left before it's enforced |

    What you have left is `quota` minus `space`. A `*` next to a number means you're over that limit. On
    recuvmonsoon, files you put in `/home/RECUVARCHIVES/` count toward this quota too.

    **Backup folder** (separate 250 GB limit on the NAS):

    ```bash
    df -h /home/recuvbackup/$USER
    ```

    `Size` is your limit, `Used` is what you're using, and `Avail` is what's left.

    **Find what's taking up space:**

    ```bash
    du -sh ~/* ~/.[!.]* 2>/dev/null | sort -h | tail -15
    ```

    This lists your 15 largest files and folders, including hidden ones such as `~/.conda`, with the largest last.

??? question "I get *Disk quota exceeded*"
    Check your usage and limits:

    ```bash
    quota -s
    ```

    You may be over your **soft** limit and past the 7-day grace period, or at your **hard** limit (see the
    question above for how to read the output). If the error
    comes from your backup folder, check it with `df -h /home/recuvbackup/$USER`. Delete files
    you don't need, or move them to your backup folder. (Moving files to `/home/RECUVARCHIVES/` doesn't help: it
    counts toward the same quota.) If you need more space, ask via [Contact & support](contact.md). See
    [Disk quotas](storage.md#disk-quotas).

??? question "How do I share files with my teammates?"
    Ask for a **project group and folder** in `/database/`: send the project name, your teammates' IdentiKeys, and
    the machines you need via [Contact & support](contact.md). Then set `umask 002` in your `~/.bashrc` so the files
    you create are shared with the group. See
    [`/database/`: shared project space](storage.md#database-shared-project-space).

??? question "Where should I keep my data?"
    | What | Where |
    |---|---|
    | Working files and job output | Your home directory |
    | Finished data to keep long-term | `/home/RECUVARCHIVES/` on recuvmonsoon (see [Data archive](archive.md)) |
    | Copies of critical files | Your backup folder, `/home/recuvbackup/identikey/` |
    | Data for a group project | A project folder in `/database/` (ask for one) |
    | Quick file sharing (temporary) | `/home/recuvbackup/Public/`, which is cleaned out periodically |

    See [Directories & storage](storage.md).

## Leaving the lab

??? question "I'm leaving the lab. What happens to my account and files?"
    Tell the admin **at least 2 weeks** before you leave. Your account and all your files are deleted on your
    departure date, with no grace period, so archive your data in `/home/RECUVARCHIVES/` or hand it over to a lab
    member before then. See [Leaving the lab](leaving.md).

## Software

??? question "MATLAB says my license has expired, or asks me to activate"
    CU's campus MATLAB licenses expire every December. Renew with **Help → Licensing → Update Current License** in
    MATLAB, or run the activation tool again. See [MATLAB](software.md#matlab).

??? question "`matlab: command not found` in my batch job"
    The short `matlab` command only works in an interactive terminal. In batch scripts, use the full path:
    `/opt/matlab_build_R2023a/bin/matlab -batch "my_script"`.

??? question "How do I install Python packages?"
    Create your own conda environment on recuvmonsoon. See [Python and conda](software.md#python-and-conda).

??? question "I need software that isn't installed"
    Ask via [Contact & support](contact.md). Don't try to install it system-wide yourself, and never use `sudo`.
