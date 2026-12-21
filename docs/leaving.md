# Leaving the lab

When you leave the lab, your cluster account is closed. Please plan ahead so that your work stays available to the
people who continue it.

!!! danger "Your account and files are deleted when you leave"
    On your departure date your account is removed from both machines, along with your home directories, your
    backup folder, and your MyCloud access. **There is no grace period.** Anything you haven't archived or handed
    over by then is permanently lost.

## 1. Tell the admin at least 2 weeks before you leave

Send the following via [Contact & support](contact.md):

- your last day
- what you'll do with your data: **archive it**, **hand it over to a lab member**, or both (see below)
- if handing over: the IdentiKey of the lab member who will take it

## 2. Decide what happens to your data

### Option A: archive it

Move your important data, scripts, and results to the archive on recuvmonsoon, in a folder named after your
IdentiKey and the period you used the cluster (start and end, as year-month):

```text
/home/RECUVARCHIVES/<identikey>_<YYYY-MM>_<YYYY-MM>/
```

For example, `abcd1234_2024-01_2027-12` for someone who started in January 2024 and left in December 2027. If you
already have a personal archive folder ending in `_present`, rename it with your end date:

```bash
mv /home/RECUVARCHIVES/${USER}_2024-01_present /home/RECUVARCHIVES/${USER}_2024-01_2027-12
```

See [Data archive](archive.md) for how the archive works.

### Option B: hand it over to a lab member

If a lab member with a recuvmonsoon account will continue your work, nominate them when you tell the admin.
Because home directories are private, the admin moves the data into their home directory and makes them its owner.
Make sure they know it's coming, and that they have enough room in their quota.

You can do both: hand over the active work, and archive the rest.

## 3. Checklist

Work through this before your last day.

- [ ] **Finish or cancel your jobs.** Check with `squeue -u $USER`; cancel with `scancel <jobid>`.
- [ ] **Clean up.** Delete scratch files, intermediate output, and duplicates. Archive only what's worth keeping.
- [ ] **Collect your data from recuvzephyr.** recuvzephyr has no archive, so copy anything worth keeping to
  recuvmonsoon (see below).
- [ ] **Check your backup folder** (`/home/recuvbackup/identikey/`). It will be deleted, so move anything worth
  keeping into your archive folder.
- [ ] **Save your environments as recipes, not copies.** Conda environments are large and easy to rebuild. Save the
  recipe instead:

    ```bash
    conda env export -n myenv > environment_myenv.yml
    ```

- [ ] **Move your data into the archive** (Option A, see below).
- [ ] **Add a `README.txt`** to your archive folder (see below).
- [ ] **Hand over your files in `/database/` project folders.** Tell your teammates, and the admin, which files there
  are yours.
- [ ] **Copy personal files** you want to keep to your own computer (see [Moving data](transfers.md#your-computer-and-the-cluster)).
- [ ] **Confirm with the admin** that you're done.

### Moving your data into the archive

On recuvmonsoon, your home directory and the archive are on the same disk, so moving is instant:

```bash
ARCHIVE=/home/RECUVARCHIVES/${USER}_2024-01_2027-12      # use your own dates
mkdir "$ARCHIVE"
mv ~/my_project "$ARCHIVE"/
mv ~/thesis_scripts "$ARCHIVE"/
```

From recuvzephyr, submit a [transfer job](transfers.md#between-recuvmonsoon-and-recuvzephyr) on recuvmonsoon that
pulls your data straight into the archive:

```bash
SRC=$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_tests/
DEST=/home/RECUVARCHIVES/${USER}_2024-01_2027-12/zephyr_my_tests/
```

### Write a README

A short note makes your archive useful to whoever opens it years from now. Create `README.txt` in your archive
folder with something like:

```text
Name:        Your Name (identikey)
Period:      2024-01 to 2027-12
Advisor:     Prof. Name
Project(s):  Short description of the work

Contents:
  my_project/        Simulation inputs, scripts, and final results for ...
  thesis_scripts/    Post-processing and plotting scripts for chapters 3-5
  environment_*.yml  Conda environments (recreate with: conda env create -f <file>)

Notes:       Anything someone continuing this work should know
             (paper/thesis references, which results are final, etc.)
```
