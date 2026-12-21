# RECUV Server Cluster

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25497525.svg)](https://doi.org/10.5281/zenodo.25497525)

The RECUV server cluster serves the data-archival and modest-sized computing needs of RECUV/IRISS personnel. It's
also a place for graduate students to get **hands-on experience with high-performance computing**: you're
encouraged to explore it, experiment, and learn by doing.

## How to cite

If this documentation helped your work, or you refer to it in a paper, thesis, or report, please cite it:

> Doddi, A., Lawrence, D., & Argrow, B. (2026). *RECUV Server Cluster: User Documentation*. Zenodo.
> [https://doi.org/10.5281/zenodo.25497525](https://doi.org/10.5281/zenodo.25497525)

??? note "BibTeX"
    ```bibtex
    @misc{doddi_recuv_cluster_docs,
      author    = {Doddi, Abhiram and Lawrence, Dale and Argrow, Brian},
      title     = {{RECUV Server Cluster: User Documentation}},
      year      = {2026},
      publisher = {Zenodo},
      doi       = {10.5281/zenodo.25497525},
      url       = {https://doi.org/10.5281/zenodo.25497525}
    }
    ```

This DOI always points to the latest version of the documentation. To cite a specific version, use the DOI listed for
that version on the [Zenodo record](https://doi.org/10.5281/zenodo.25497525).

### Acknowledgment

If a venue doesn't allow citing documentation, or you'd like to credit the cluster as well, add this to your
Acknowledgments section:

> This work used the RECUV server cluster, maintained by the Research and Engineering Center for Unmanned Vehicles
> (RECUV) at the University of Colorado Boulder (<https://doi.org/10.5281/zenodo.25497525>).

!!! tip "Why it matters"
    Every citation and acknowledgment shows that the cluster is being used. That's what helps us get funding to
    maintain and expand it.

## The machines

| Machine | Role | Use it for |
|---|---|---|
| **recuvmonsoon** | Compute / archive server | Production jobs (Slurm `main` queue) and long-term data archive |
| **recuvzephyr** | Test workstation | Testing and debugging jobs (Slurm `debug` queue) |
| **recuvbackup** | Network-attached storage (NAS) | Personal backups of critical data |

!!! tip "New here?"
    Start with the **[Getting started](getting-started.md)** guide. It takes you from your first login to your first
    job in about 15 minutes.

## Getting help

For general questions, and for requests such as new software or more storage, message **Abhiram Doddi** in the
**Argrow-LawrenceHPC** Slack workspace. See [Contact & support](contact.md) for details.
