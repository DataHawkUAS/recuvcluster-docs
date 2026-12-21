# System overview

The cluster has four elements connected by a Gigabit (1 Gbps) smart network switch (Netgear GS305E) named **gust**.

| Element | Hostname | Static IP address |
|---|---|---|
| Compute / archive server | `recuvmonsoon` | 172.25.20.21 |
| Test workstation | `recuvzephyr` | 172.25.20.23 |
| Backup NAS | `recuvbackup` | 172.25.20.24 |
| Network switch | `gust` | 172.25.20.26 |

```mermaid
graph LR
    monsoon["recuvmonsoon<br/>compute / archive<br/>172.25.20.21"]
    zephyr["recuvzephyr<br/>test workstation<br/>172.25.20.23"]
    backup["recuvbackup<br/>backup NAS<br/>172.25.20.24"]
    gust(("gust<br/>1 Gbps switch<br/>172.25.20.26"))
    cu["CU network"]
    monsoon --- gust
    zephyr --- gust
    backup --- gust
    gust --- cu
```

## Intended use

**recuvmonsoon** is primarily a long-term data-archive server with ~160 TB of storage, but it also has substantial
compute: 1 TB of memory, 128 CPU cores, and a GPU. Jobs are limited to 3 days of run time, so that
queued jobs don't wait too long for resources.

**recuvzephyr** is the **training-wheels machine**. It has much more limited memory, CPU, and GPU, and is meant for
learning, testing, and debugging. It runs the same operating system and mostly the same software as recuvmonsoon
(see [Software](software.md) for the differences). Get your job working on recuvzephyr's `debug` queue first, then
submit the full-size run to recuvmonsoon's `main` queue. See [Getting started](getting-started.md) for this workflow.

**recuvbackup** is set up to hold user backups of critical data.

All users get adequate storage on both machines. If you need more, ask for it (see [Contact & support](contact.md)).
The directory layout (see [Directories & storage](storage.md)) is designed to make transfers between the machines easy.
