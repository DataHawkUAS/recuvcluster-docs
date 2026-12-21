# System overview

The cluster has four elements connected by a Gigabit (1 Gbps) smart network switch (Netgear GS305E) named **gust**.

| Element | Hostname | Static IP address |
|---|---|---|
| Compute / archive server | `recuvmonsoon` | 172.25.20.21 |
| Test workstation | `recuvzephyr` | 172.25.20.23 |
| Backup NAS | `recuvbackup` | 172.25.20.24 |
| Network switch | `gust` | 172.25.20.26 |

```mermaid
flowchart LR
    you(["<span style='color:#ffffff'>👩‍💻 <b>You</b><br/>campus or CU VPN</span>"])

    subgraph cluster["⚡ RECUV server cluster"]
        direction TB
        gust{{"<span style='color:#ffffff'>🔀 <b>gust</b><br/>1 Gbps switch<br/><small>172.25.20.26</small></span>"}}
        zephyr["<span style='color:#ffffff'>🧪 <b>recuvzephyr</b><br/>Test workstation<br/>16 threads · 128 GB · GPU<br/><small>172.25.20.23</small></span>"]
        monsoon["<span style='color:#ffffff'>🖥️ <b>recuvmonsoon</b><br/>Compute &amp; archive<br/>128 cores · 1 TB · GPU<br/><small>172.25.20.21</small></span>"]
        backup["<span style='color:#212121'>💾 <b>recuvbackup</b><br/>Backup NAS · 18 TB<br/><small>172.25.20.24</small></span>"]
        gust ===|1 Gbps| zephyr
        gust ===|1 Gbps| monsoon
        gust ===|1 Gbps| backup
    end

    you ==>|ssh / sftp| cluster

    classDef compute fill:#3f51b5,stroke:#1a237e,stroke-width:2px
    classDef test fill:#00897b,stroke:#004d40,stroke-width:2px
    classDef storage fill:#ffb300,stroke:#e65100,stroke-width:2px
    classDef network fill:#546e7a,stroke:#263238,stroke-width:2px
    classDef user fill:#d81b60,stroke:#880e4f,stroke-width:2px
    class monsoon compute
    class zephyr test
    class backup storage
    class gust network
    class you user
    style cluster fill:transparent,stroke:#7986cb,stroke-width:2px,stroke-dasharray:6 4
    linkStyle default stroke-width:3px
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
