# Running jobs (Slurm)

Both recuvmonsoon and recuvzephyr use the [Slurm](https://slurm.schedmd.com/documentation.html) workload manager.
Slurm gives your job the resources it asks for, for a fixed length of time. It starts and tracks the job, and queues
it when the resources are busy. New to Slurm? See the
[Slurm documentation](https://slurm.schedmd.com/documentation.html),
[command summary](https://slurm.schedmd.com/pdfs/summary.pdf), and
[man pages](https://slurm.schedmd.com/man_index.html).

## Queues and limits

Each machine runs its own Slurm scheduler with **one queue** (Slurm calls queues *partitions*). A job always runs on
the machine you submit it from, so log in to the machine you want to use.

| Machine | Queue | Intended use | Max run time per job | Per-user limits |
|---|---|---|---|---|
| recuvzephyr | `debug` | **Training wheels.** Learning Slurm, testing and debugging your scripts, and small trial runs before you scale up | 12 hours | None |
| recuvmonsoon | `main` | **Production.** Your full-size, computationally intensive runs, once they work on recuvzephyr | 3 days (1 day with the `cfd` QoS) | 96 CPU cores and 768 GB memory (more with the `cfd` QoS) |

Both queues are the default on their machine, so `--partition` is optional. It's still good practice to include it,
so you can tell at a glance where a script is meant to run.

On recuvmonsoon, the per-user limits apply to **all of your running jobs together**. Jobs that would go over them
wait in the queue until your other jobs finish.

### QoS: where recuvmonsoon's limits come from

On recuvmonsoon, the limits on your jobs are set by a **QoS** (quality of service) attached to your account, not by
the queue itself. There are three QoS on the `main` queue:

| QoS | For | Max time per job | CPU and memory limits | Who can use it |
|---|---|---|---|---|
| `main` | Everyday production runs | 3 days | **Per user:** 96 cores and 768 GB across all your running jobs | Everyone. It's the default, used automatically |
| `cfd` | Large runs, such as CFD simulations, that need a bigger share of the machine | 1 day | **Per job:** up to 128 cores and 1,000 GB (the whole machine) | Users who need it. [Ask to be added](#getting-access-to-the-cfd-qos) |
| `unlimited` | Admin testing | None | None | **Admins only.** Not available to users |

`main` suits most work. `cfd` trades a shorter time limit (1 day) for a much bigger slice of the machine, so that
large simulations, which are possible on recuvmonsoon though it isn't a big HPC system, can run in reasonable time.

!!! note "Why does `sinfo` say the time limit is *infinite*?"
    `sinfo` shows the queue's own limit, which isn't used on recuvmonsoon. Your real limit comes from your QoS
    (3 days for `main`, 1 day for `cfd`).

#### Using the `cfd` QoS

Once you've been added, ask for it in your job script. Without this line, your job uses `main`:

```bash
#SBATCH --qos=cfd
#SBATCH --time=1-00:00:00       # at most 1 day
#SBATCH --ntasks=128            # up to the whole machine
#SBATCH --mem=900G
```

A job that asks for most of the machine waits until that much is free, and while it runs, other users' jobs wait.
As with any big run, **post a note in `#general` on Slack before you submit** (see
[Sharing the machine](#sharing-the-machine-when-its-busy)).

#### Getting access to the `cfd` QoS

Any user can ask. Send a short note via [Contact & support](contact.md) saying what you're running and roughly
how many cores, how much memory, and how long it needs. The `unlimited` QoS is reserved for admin testing and isn't
granted to users.

### Check which queues and QoS you can use

On either machine, list the queues:

```bash
sinfo -s
```

On **recuvmonsoon**, see which QoS you have. The `QOS` column lists every QoS you can use; `Def QOS` is the one your
jobs get when you don't ask:

```bash
sacctmgr show assoc where user=$USER format=User,QOS%30,DefaultQOS
```

See the limits of each QoS (`MaxTRESPU` is per user, `MaxTRES` is per job):

```bash
sacctmgr show qos format=Name,MaxWall,MaxTRESPU%25,MaxTRES%25
```

The list also shows `normal`, Slurm's built-in QoS. It isn't used on recuvmonsoon, so you can ignore it.

Check whether a particular QoS would accept a job, without actually submitting anything:

```bash
sbatch --test-only --qos=cfd --time=1 --wrap=hostname
```

If you have access, this prints when the job *would* start. If you don't, it prints
`Invalid qos specification`.

On **recuvzephyr** there are no QoS or per-user limits, and every user can use the `debug` queue.

## Sharing the machine when it's busy

!!! danger "Always use Slurm"
    Run all your programs through Slurm (`sbatch` or `srun`). Never run scripts or jobs directly on the command
    line, and never attempt to use `sudo`.

Each machine has one queue shared by everyone, so users coordinate with each other when it's busy:

- **See who's using the machine:**

    ```bash
    squeue                   # all running (R) and waiting (PD) jobs, with their owners
    ```

- **Urgent deadline?** Message the users whose jobs are waiting and ask whether they could hold them for a while.
- **Hold and release your own waiting jobs** when someone asks you to make room:

    ```bash
    scontrol hold <jobid>        # keep a waiting job from starting
    scontrol release <jobid>     # let it start again
    ```

    You can only hold jobs that haven't started yet. A running job can only be cancelled (`scancel <jobid>`).

- **Planning a big run?** Before you submit a very large job or a long series of jobs, post a note in the
  `#general` channel on Slack as a courtesy to other users.

## Job priority

**On recuvzephyr** (`debug`), waiting jobs run in roughly the order they were submitted.

**On recuvmonsoon** (`main`), when the machine is busy Slurm decides which waiting job runs next using:

- **Fair-share:** this is the main factor. The more computing you've used recently, the lower your priority. Your
  past usage counts for less and less over time (it halves every 7 days).
- **Waiting time:** a job's priority slowly rises the longer it waits.

Job size doesn't affect priority. But Slurm can start a smaller, shorter job early if it fits in a gap without
delaying higher-priority jobs. **Asking for a realistic run time (`--time`) and only the resources you need often
gets your job started sooner.**

To see where your jobs stand:

```bash
squeue -u $USER          # your queued and running jobs
sprio -u $USER           # priority breakdown of your waiting jobs (recuvmonsoon)
sshare -u $USER          # your fair-share standing (recuvmonsoon)
```

## Requesting resources

Use the standard Slurm options for CPUs, memory, and time. To use the GPU, add:

```bash
--gres=gpu:1
```

### Your job gets exactly what it asks for

On both machines, Slurm keeps each job inside the resources it requested. This protects your job from others,
and everyone else's from yours:

| Resource | What happens |
|---|---|
| **CPUs** | Your job can only use the cores it asked for (`--ntasks` × `--cpus-per-task`). A program that starts more threads than that runs them on the same cores, so it's slower, but it doesn't affect anyone else. |
| **Memory** | If your job uses more than it asked for (`--mem`), Slurm stops it with the state `OUT_OF_MEMORY`. If you don't set `--mem`, your job gets **7.8 GB per CPU** it requested. |
| **GPU** | Only jobs that request `--gres=gpu:1` can see or use the GPU. |

### Find out what your job really used

After a job finishes on recuvmonsoon, check its peak memory use (`MaxRSS`) and run time:

```bash
sacct -j <jobid> --format=JobID,JobName,ReqMem,MaxRSS,Elapsed,State
```

`MaxRSS` appears on the lines for your job's steps (for example `12345.batch` or `12345.0`). Use it to set `--mem`
for your next run: add a safety margin of about 20%. While a job is running, `sstat -j <jobid>` shows its current
usage. (recuvzephyr doesn't keep a job history, so `sacct` isn't available there. Use `sstat` while the job
runs.)

### Interactive example

Print the hostname using 6 CPU cores, 24 GB of memory, and the GPU on recuvmonsoon:

```bash
srun -n 6 --mem=24G --gres=gpu:1 --time=00:05:00 hostname
```

### Batch script example

Save this as `myjob.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=myjob
#SBATCH --partition=main          # use "debug" on recuvzephyr
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00           # hh:mm:ss, at most 3 days (3-00:00:00) on main
#SBATCH --output=%x-%j.out        # job name and job ID
##SBATCH --gres=gpu:1             # remove one "#" to request the GPU

./my_program
```

Then submit it and check on it:

```bash
sbatch myjob.sh
squeue -u $USER
scancel <jobid>      # cancel a job if needed
```
