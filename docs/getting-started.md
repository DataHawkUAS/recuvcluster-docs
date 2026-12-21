# Getting started

Welcome! The RECUV server cluster was built so that graduate students can get **hands-on experience with
high-performance computing (HPC)**. recuvmonsoon is a small version of a supercomputer: it runs Linux and the Slurm
job scheduler, and it has many CPU cores, a large amount of memory, a GPU, and shared storage. These are the same
tools used on CU's [Alpine](https://curc.readthedocs.io/en/latest/clusters/alpine/index.html) supercomputer and at
national computing centers. What you learn here carries straight over to them.

**Nobody expects you to know HPC already.** This guide takes you from your first login to your first job. Mistakes
are a normal part of learning, so explore, experiment, and ask questions, while following a few simple
[cluster rules](#cluster-rules).

## Why it's safe to experiment

- **recuvzephyr is your training-wheels machine.** It's a separate workstation with the same operating system and
  mostly the same software as recuvmonsoon. Try things there first. If a test job crashes on recuvzephyr, nothing
  on recuvmonsoon is affected.
- **Your files are yours.** Your home directory is private. Other users can't see, change, or delete your files,
  and you can't accidentally delete theirs.
- **Every job stays in its own lane.** Slurm gives each job only the CPUs, memory, and GPU it asked for. If your
  job misbehaves (say, it uses far too much memory), Slurm stops *your* job, and everyone else's keeps running.
- **A failed job is a lesson, not a disaster.** If a job fails, Slurm stops it and writes an output file telling you
  what happened. Read it, fix your script, and submit it again. Every HPC user does this all the time.
- **Help is available.** If you're stuck, ask (see [Getting help](#getting-help)).

## The cluster at a glance

| Machine | What it is | Slurm queue | Max time per job | Use it for |
|---|---|---|---|---|
| **recuvzephyr** | Test workstation: 16 threads, 128 GB memory, 1 GPU | `debug` | 12 hours | Learning, testing, and debugging your jobs |
| **recuvmonsoon** | Compute / archive server: 128 cores, 1 TB memory, 1 GPU, ~160 TB storage | `main` | 3 days | Your real, computationally intensive runs |
| **recuvbackup** | Backup storage (NAS) | — | — | Backups of your important files |

See [Hardware specifications](specs.md) for the full details.

## How you'll work

```mermaid
graph LR
    A["Write or set up<br/>your code"] --> B["Test small on<br/>recuvzephyr<br/>(debug queue)"]
    B -->|"fix and repeat"| B
    B -->|"it works"| C["Run the full job on<br/>recuvmonsoon<br/>(main queue)"]
    C --> D["Back up results<br/>to your backup folder"]
```

1. **Test on recuvzephyr.** Run a small version of your job: fewer cores, a smaller problem, a short time limit.
   Make sure it starts, runs, and writes output correctly.
2. **Scale up on recuvmonsoon.** Once it works, submit the full-size job to the `main` queue.
3. **Back up your results.** Copy what matters to `/home/recuvbackup/identikey/` (see [Directories & storage](storage.md)).

## Your first session

The steps below take about 15 minutes. Replace `identikey` with your own IdentiKey.

### 1. Log in to recuvzephyr

Connect to the CU network (on campus, or through the CU VPN), then:

```bash
ssh identikey@recuvzephyr.int.colorado.edu
```

New to the terminal? See [Logging in](login.md) for details.

### 2. Look around

These commands are all safe. They only show information:

```bash
hostname        # which machine am I on?
nproc           # how many CPU threads does it have?
free -h         # how much memory?
nvidia-smi      # what GPU is there, and is anyone using it?
quota -s        # how much disk space can I use?
ls /opt         # what software is installed?
```

### 3. Meet Slurm

Slurm is the scheduler: you tell it what your job needs, and it runs the job when the resources are free.

```bash
sinfo           # which queues are there, and are they up?
squeue          # which jobs are running or waiting right now?
```

### 4. Run your first job

```bash
srun --ntasks=1 --time=00:01:00 hostname
```

Slurm found room for your job, ran `hostname` on the compute resources, and printed the result. Now try the GPU:

```bash
srun --ntasks=1 --gres=gpu:1 --time=00:01:00 nvidia-smi
```

### 5. Submit your first batch job

Most real work runs as **batch jobs**: you write a script, submit it, and Slurm runs it even after you log out.
Create a file called `hello.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=hello
#SBATCH --partition=debug        # the recuvzephyr test queue
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=2G
#SBATCH --time=00:05:00
#SBATCH --output=hello-%j.out    # %j is replaced by the job ID

echo "Hello from $(hostname)"
echo "I was given $SLURM_CPUS_PER_TASK CPUs"
sleep 30
echo "Done!"
```

Submit it, watch it, and read the output:

```bash
sbatch hello.sh            # prints "Submitted batch job <jobid>"
squeue -u $USER            # see it waiting (PD) or running (R)
cat hello-<jobid>.out      # read the output when it finishes
```

### 6. Move to recuvmonsoon

Log in to recuvmonsoon and run the same script. Change one line:

```bash
#SBATCH --partition=main         # the recuvmonsoon production queue
```

That's the whole workflow. From here, replace `hello.sh` with your own program and grow the resources as you need
them.

## Cluster rules

The cluster is shared by everyone, so a few rules are firm:

!!! danger "Always follow these rules"
    - **ALWAYS run your programs through Slurm** (`sbatch` or `srun`). **NEVER** run scripts or jobs directly on the
      command line. A program started outside Slurm takes resources that Slurm has already promised to other
      people's jobs.
    - **NEVER attempt to run `sudo`** on any machine. If you need software installed or something changed, ask
      (see [Contact & support](contact.md)).
    - **Give notice before a big run.** If you're about to submit a very large job, or a long series of jobs, post a
      short note in the `#general` channel on Slack so others can plan around it.

## Sharing the machine

There's one queue on each machine, shared by everyone. When it's busy, sort things out together:

- **Need resources urgently?** If you have a deadline and the queue is full, check who is using the machine with
  `squeue`, and ask them on Slack whether they could hold their waiting jobs for a while.
- **Asked to make room?** You can hold your *waiting* jobs, and release them later:

    ```bash
    scontrol hold <jobid>        # keep a waiting job from starting
    scontrol release <jobid>     # let it start again
    ```

    Jobs that are already running can't be paused, only cancelled (`scancel <jobid>`).

- **Be considerate.** A quick message goes a long way. Everyone has deadlines at some point.

See [Sharing the machine when it's busy](slurm.md#sharing-the-machine-when-its-busy) for more.

## Good habits

- **Ask for what you need.** Requesting realistic CPUs, memory, and time often gets your job started sooner (see
  [Job priority](slurm.md#job-priority)).
- **Start small, then scale up.** A 5-minute test on recuvzephyr can save a failed 3-day run on recuvmonsoon.
- **Keep shared spaces tidy.** Delete files you no longer need, and ask for a project folder in `/database/` for
  data your group shares, instead of making copies.
- **Back up what matters.** Keep important results in your backup folder.

## Where to go next

- [Logging in](login.md): VPN, SSH, and connecting from your computer
- [Directories & storage](storage.md): where to put your files, quotas, and backups
- [Data archive](archive.md): how to archive finished work for the lab
- [Running jobs (Slurm)](slurm.md): queues, limits, job scripts, and priority
- [Software](software.md): what's installed and how to set up MATLAB, STAR-CCM+, and more
- [Hardware specifications](specs.md): the machines in detail
- [FAQ & troubleshooting](faq.md): answers to common problems

## Learn more about HPC

- [CU Research Computing documentation](https://curc.readthedocs.io/): CU's own HPC guides, written for students
- [Slurm quick start](https://slurm.schedmd.com/quickstart.html): the official introduction to Slurm
- [HPC Carpentry](https://www.hpc-carpentry.org/): free, beginner-friendly HPC lessons

## Getting help

Stuck, or not sure if something is OK to try? Ask! See [Contact & support](contact.md). When you report a problem,
include the machine name, the job ID, and the exact error message.
