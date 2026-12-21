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
| recuvmonsoon | `main` | **Production.** Your full-size, computationally intensive runs, once they work on recuvzephyr | 3 days | 96 CPU cores and 768 GB memory |

Both queues are the default on their machine, so `--partition` is optional. It's still good practice to include it,
so you can tell at a glance where a script is meant to run.

On recuvmonsoon, the per-user limits apply to **all of your running jobs together**. Jobs that would go over them
wait in the queue until your other jobs finish.

### QoS: where recuvmonsoon's limits come from

On recuvmonsoon, the limits above are set by a **QoS** (quality of service) attached to your account, not by the
queue itself. Most users have the `main` QoS, and it's used automatically. Some projects are given other QoS with
different limits. If you have one, add it to your job script:

```bash
#SBATCH --qos=<name>
```

!!! note "Why does `sinfo` say the time limit is *infinite*?"
    `sinfo` shows the queue's own limit, which isn't used on recuvmonsoon. Your real limit comes from your QoS
    (3 days for `main`).

### Check which queues and QoS you can use

On either machine, list the queues:

```bash
sinfo -s
```

On **recuvmonsoon**, see which QoS your account has, and the limits of each:

```bash
sacctmgr show assoc where user=$USER format=Partition,QOS%30,DefaultQOS
sacctmgr show qos format=Name,MaxWall,MaxTRESPU%25
```

In the first command's output, an empty `Partition` column means you can use every queue. `DefaultQOS` is what
your jobs get when you don't ask for one.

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
