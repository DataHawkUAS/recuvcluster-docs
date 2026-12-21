# Data archive (RECUVARCHIVES)

`/home/RECUVARCHIVES/` is the long-term home for the **finished work of the RECUV and IRISS labs**: datasets,
simulation results, scripts, and documents worth keeping. It lives on recuvmonsoon's ~160 TB storage array and is
the cluster's main purpose as an archive server.

An archive is how the lab passes knowledge on. The dataset you archive today could be the starting point for the
next student's thesis.

!!! warning "Everything you add to the archive counts against your disk quota"
    Files you put in `/home/RECUVARCHIVES/`, or that you own there, count toward **your own** recuvmonsoon disk
    quota (1 TB by default), exactly as if they were in your home directory. Moving files from your home directory
    to the archive **does not free up any space**. Before archiving anything large, check your quota with
    `quota -s`, and ask for an increase if you need one (see [step 1](#1-check-the-size-and-your-quota)).

## How it's organized

The top level holds only two kinds of folders:

| Kind | Folder name | Owned by | Example |
|---|---|---|---|
| **Personal** | `<identikey>_<YYYY-MM>_<YYYY-MM>`: your IdentiKey, then the start and end of your time on the cluster | You | `abcd1234_2024-01_2027-12` |
| **Project** | The project's name | A project group | `MITTEN-CI` |

Everything else goes **inside** one of these. Please don't create loose files or folders at the top level.

While you're still in the lab, use `present` as the end date (for example `abcd1234_2024-01_present`). Rename it
with your actual end date when you leave (see [Leaving the lab](leaving.md)).

## Who can see what

The archive is **open to the lab** by default:

- **Everyone with a recuvmonsoon account can read** archived files, so the lab can learn from past work.
- **Only you can change or delete** what you added. Nobody else can remove your files, and you can't remove theirs.

If something shouldn't be visible to everyone (for example, data under a sharing agreement), restrict it:

```bash
chmod -R o-rwx /home/RECUVARCHIVES/abcd1234_2024-01_present/restricted_data   # hide it from other users
```

To share a restricted folder with specific people, ask for a project group (see
[Project archives](#project-archives)).

!!! warning
    Never use `chmod 777` on anything in the archive. It would let any user change or delete your files.

## Archiving step by step

### 1. Check the size, and your quota

Files in the archive **count toward your recuvmonsoon disk quota** (1 TB by default). Check both:

```bash
du -sh ~/my_dataset      # how big is it?
quota -s                 # how much room do you have?
```

If it won't fit, **ask for a quota increase before you start**. Send the dataset's size and what it is via
[Contact & support](contact.md).

### 2. Create your folder

```bash
mkdir /home/RECUVARCHIVES/${USER}_2024-01_present     # use your own start date
```

### 3. Move or copy your data in

- **From your recuvmonsoon home directory:** use `mv`. It's instant, because home and the archive are on the same disk.

    ```bash
    mv ~/my_dataset /home/RECUVARCHIVES/${USER}_2024-01_present/
    ```

- **From recuvzephyr:** submit a [transfer job](transfers.md#between-recuvmonsoon-and-recuvzephyr) on recuvmonsoon
  that pulls the data straight into your archive folder:

    ```bash
    SRC=$USER@recuvzephyr.int.colorado.edu:/home/$USER/my_results/
    DEST=/home/RECUVARCHIVES/${USER}_2024-01_present/my_results/
    ```

- **From your own computer:** use `rsync`, `scp`, or an SFTP program (see
  [Moving data](transfers.md#your-computer-and-the-cluster)).

Software environments are large and easy to rebuild. Archive the recipe instead of the environment:

```bash
conda env export -n myenv > /home/RECUVARCHIVES/${USER}_2024-01_present/environment_myenv.yml
```

## Project archives

For data that belongs to a project or group rather than one person, ask for a **project archive folder**. Send the
project name and the members' IdentiKeys via [Contact & support](contact.md). The admin creates
`/home/RECUVARCHIVES/<project>/`, owned by a project group, so that all members can add to it.

As with [`/database/` project folders](storage.md#database-shared-project-space), log out and back in after you're
added to the group, and set `umask 002` in your `~/.bashrc` so the files you add can be managed by your teammates.

## Finding things in the archive

```bash
ls /home/RECUVARCHIVES/                       # browse the top level
du -sh /home/RECUVARCHIVES/<folder>           # how big is it?
find /home/RECUVARCHIVES -iname "*windfarm*"  # search by name
```

If you use someone's archived data in your work, credit them.
