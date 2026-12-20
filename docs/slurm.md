# Running jobs (Slurm)

Both recuvmonsoon and recuvzephyr use the [Slurm](https://slurm.schedmd.com/documentation.html) workload manager.
Slurm gives your job the resources it asks for, for a fixed length of time. It starts and tracks the job, and queues
it when the resources are busy. New to Slurm? See the
[Slurm documentation](https://slurm.schedmd.com/documentation.html),
[command summary](https://slurm.schedmd.com/pdfs/summary.pdf), and
[man pages](https://slurm.schedmd.com/man_index.html).

## Queues and limits

| Machine | Queue (partition) | Purpose | Max run time per job |
|---|---|---|---|
| recuvzephyr | `debug` | Testing and debugging | 12 hours |
| recuvmonsoon | `main` | Production runs | 3 days |

On recuvmonsoon, the CPUs and memory used by **all of your running jobs together** are capped at:

| Resource | Per-user limit |
|---|---|
| CPU cores | 96 (of 128) |
| Memory | 768 GB (of 1 TB) |

Jobs that would go over these limits wait in the queue until your other jobs finish.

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
