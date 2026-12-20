# RECUV Server Cluster

The RECUV server cluster serves the data-archival and modest-sized computing needs of RECUV/IRISS personnel.

| Machine | Role | Use it for |
|---|---|---|
| **recuvmonsoon** | Compute / archive server | Production jobs (Slurm `main` queue) and long-term data archive |
| **recuvzephyr** | Test workstation | Testing and debugging jobs (Slurm `debug` queue) |
| **recuvbackup** | Network-attached storage (NAS) | Personal backups of critical data |

## Quick start

1. Connect to the CU network (on campus, or through the CU VPN).
2. Log in with your IdentiKey: `ssh identikey@recuvmonsoon.int.colorado.edu`
3. Try your job on **recuvzephyr** first, then submit the production run on **recuvmonsoon**.

## Getting help

For general questions, and for requests such as new software or more storage, message **Abhiram Doddi** in the
**Argrow-LawrenceHPC** Slack workspace. See [Contact & support](contact.md) for details.
