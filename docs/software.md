# Software

Shared software is installed in `/opt/` on recuvmonsoon and recuvzephyr. The two machines have mostly the same
software, so recuvzephyr can serve as a test environment for recuvmonsoon. Where the versions differ, the tables
below show both. Check that your test on recuvzephyr uses the same version you'll run on recuvmonsoon.

Only system admins can install software in `/opt/`. To request a new package or version, see
[Contact & support](contact.md). You can install Python packages for yourself with conda (see below).

## How software is set up

There is no `module` system. Commonly used tools are added to your environment automatically when you log in.
Others you run using their full path, shown in the tables below.

!!! tip "Use full paths in batch scripts"
    Some shortcuts (such as `matlab`) only work in an interactive terminal. In Slurm batch scripts, use the full
    path to the program.

## Installed software

"✓" means installed (version not listed); "—" means not installed on that machine.

### Compilers, GPU, and parallel computing

| Software | recuvmonsoon | recuvzephyr | How to use |
|---|---|---|---|
| GCC / GFortran | 13.3 | 13.3 | `gcc`, `g++`, `gfortran` |
| CUDA Toolkit (default) | 12.6 | 12.2 | `nvcc`; `CUDA_HOME` is set for you |
| CUDA Toolkit 13.0 | 13.0 | — | `/opt/cuda/bin/nvcc` |
| NVIDIA Nsight Systems / Compute | ✓ | ✓ | `nsys`, `ncu` (GPU profiling) |
| MPICH | 3.0.4 | 3.0.4 | `mpirun`, `mpicc`, `mpif90` |
| METIS (graph partitioning) | 5.2.1 | ✓ | `gpmetis` and other METIS tools |

### General-purpose languages and tools

| Software | recuvmonsoon | recuvzephyr | How to use |
|---|---|---|---|
| Miniconda (Python) | conda 26.1, Python 3.13 | — | `conda` (see [Python and conda](#python-and-conda)) |
| System Python | 3.12 | 3.12 | `python3` |
| Julia | 1.11.4 | 1.12.2 | `julia` |
| MATLAB | R2023a | R2023a | `matlab`; see [MATLAB](#matlab) |
| ParaView (with MPI) | 5.13.3 | 5.13.3 | `/opt/ParaView-5.13.3-MPI-Linux-Python3.10-x86_64/bin/paraview`, `pvbatch`, `pvpython` |
| Docker | 29.2 | 29.1 | `docker`. Access must be granted by an admin (see [Docker](#docker)) |

### Weather and atmospheric modeling

| Software | recuvmonsoon | recuvzephyr | Location |
|---|---|---|---|
| WRF (Weather Research and Forecasting model) | 4.7.1 | 4.6.1 | `/opt/WRF` |
| WPS (WRF Pre-Processing System) | 4.6.0 | 4.6.0 | `/opt/WPS` (`geogrid.exe`, `ungrib.exe`, `metgrid.exe`) |
| WRF libraries (netCDF, GRIB2) | netCDF 4.7.2, netCDF-Fortran 4.5.2 | ✓ | `/opt/wrf_dependencies` |
| PnetCDF | 1.12.1 | — | `/opt/wrf_dependencies/pnetcdf` |
| MPAS-Atmosphere | 8.3.1 | 8.2.2 | `/opt/MPAS-Model` (`atmosphere_model`, `init_atmosphere_model`) |
| MPAS-Tools | 1.4.0 | — | `/opt/MPAS-Tools` |
| MPAS Limited-Area | 2.2 | ✓ | `/opt/MPAS-Limited-Area` |
| MPAS plotting tools | ✓ | ✓ | `/opt/MPAS-Plotting` |
| MPAS mesh-generation scripts | ✓ | — | `/opt/MPAS_mesh_gen_scripts` |
| convert_mpas | ✓ | ✓ | `/opt/convert_mpas` |
| JIGSAW (mesh generation, Python) | 1.1.0 | — | `/opt/jigsaw-python` |
| ERA5 to WPS intermediate format | ✓ | — | `/opt/era5_to_int` |
| FastEddy (GPU large-eddy simulation) | 4.0 | 4.0 | `/opt/FastEddy-model/SRC/FEMAIN/FastEddy`. Tutorials in `/opt/FastEddy-model/tutorials`; [documentation](https://fasteddy-model.readthedocs.io/) |

### Engineering and photogrammetry

| Software | recuvmonsoon | recuvzephyr | How to use |
|---|---|---|---|
| Simcenter STAR-CCM+ | 20.04.007 (2506) | ✓ | `starccm+` (see [STAR-CCM+](#simcenter-star-ccm)) |
| OpenDroneMap (ODM) | 2.9.2 | ✓ | `odm-submit`, `odm-status` (see [OpenDroneMap](#opendronemap)) |
| Agisoft Metashape Professional | — | 2.3 | `/opt/metashape-pro/metashape.sh` (see [Agisoft Metashape](#agisoft-metashape)) |

## MATLAB

MATLAB on the cluster uses **CU Boulder's campus-wide MATLAB license**. It's free for CU Boulder students, faculty,
and staff for academic teaching and research (see [OIT's MATLAB page](https://oit.colorado.edu/software-hardware/software-downloads-and-licensing/matlab)
for the full terms). Each user activates MATLAB once, with their own MathWorks account.

### 1. Get a MathWorks account linked to CU Boulder

Follow the steps for your role. They walk you through creating a MathWorks account with your CU email and linking
it to the campus license:

- [Instructions for students](https://cuservices.colorado.edu/matlab/download/student.html) (CU login required)
- [Instructions for faculty and staff](https://cuservices.colorado.edu/matlab/download/faculty.html) (CU login required)
- [CU Boulder MathWorks portal](https://www.mathworks.com/academia/tah-portal/university-of-colorado-boulder-361635.html)

You don't need to download or install MATLAB yourself. It's already installed on the cluster.

### 2. Activate MATLAB on the cluster

The activation tool opens a window, so you need a connection that can display graphics (X forwarding):

- **macOS:** install [XQuartz](https://www.xquartz.org/), then connect with `ssh -X`.
- **Windows:** use [MobaXterm](https://mobaxterm.mobatek.net/), which has X forwarding built in.
- **Linux:** connect with `ssh -X`.

```bash
ssh -X identikey@recuvmonsoon.int.colorado.edu
/opt/matlab_build_R2023a/bin/activate_matlab.sh
```

In the window, choose **Activate automatically using the internet**, sign in with your MathWorks account, and choose
the University of Colorado Boulder license. When it's done, your license file is saved in
`~/.matlab/R2023a_licenses/`.

Activation is tied to the machine, so **repeat this on recuvzephyr** if you plan to use MATLAB there too.

### 3. Renew every December

CU's campus licenses expire in December each year. To renew, start MATLAB (`matlab`) and choose
**Help → Licensing → Update Current License**. If your license has already expired, run
`activate_matlab.sh` again as in step 2.

### Running MATLAB in Slurm jobs

In batch scripts, use the full path and run without the graphical interface:

```bash
/opt/matlab_build_R2023a/bin/matlab -batch "my_script"
```

### MATLAB help

- Activation or license problems: [MathWorks support](https://www.mathworks.com/support/contact_us.html), or the
  CU IT Service Center ([oithelp@colorado.edu](mailto:oithelp@colorado.edu), 303-735-4357).
- Free MATLAB courses: [MATLAB Academy](https://matlabacademy.mathworks.com).

## Simcenter STAR-CCM+

STAR-CCM+ 2506 (20.04.007) is installed at:

```
/opt/starccm/20.04.007-R8/STAR-CCM+20.04.007-R8/star/bin/starccm+
```

### Licensing

STAR-CCM+ on the cluster uses Siemens' cloud **Power-on-Demand (POD)** licensing. You need your own
**POD key** (a license code from Siemens) to run it; it isn't provided by the cluster. The license server is reached over the internet
at `1999@flex.cd-adapco.com`. Nothing needs to be set up on the cluster.

!!! warning "Keep your POD key private"
    A POD key works like a password for paid compute time. Don't put it in job scripts, shared folders, or
    anything you share or commit to Git. Store it in a private file instead:

    ```bash
    echo "YOUR-POD-KEY" > ~/.starccm_podkey
    chmod 600 ~/.starccm_podkey
    ```

### Running a simulation with Slurm

Save this as `starccm.sh` in the folder with your `.sim` file. Change the resources and the file name to suit
your case:

```bash
#!/bin/bash
#SBATCH --job-name=my_sim
#SBATCH --partition=main
#SBATCH --ntasks=32                # number of cores (at most 96 per user on recuvmonsoon)
#SBATCH --cpus-per-task=1
#SBATCH --mem=128G
#SBATCH --time=24:00:00            # at most 3-00:00:00 on main
#SBATCH --output=starccm_%j.out
#SBATCH --error=starccm_%j.err

export PATH=$PATH:/opt/starccm/20.04.007-R8/STAR-CCM+20.04.007-R8/star/bin

SIMFILE=my_simulation.sim
PODKEY=$(cat ~/.starccm_podkey)

# Tell STAR-CCM+ which machine(s) Slurm assigned to this job
scontrol show hostname $SLURM_JOB_NODELIST > machinefile

starccm+ -machinefile machinefile -np $SLURM_NTASKS \
         -power -podkey "$PODKEY" -licpath 1999@flex.cd-adapco.com \
         -batch run -load "$SIMFILE"
```

Submit it with `sbatch starccm.sh`. For large simulations that need more than 96 cores or 768 GB, ask for access to
the [`cfd` QoS](slurm.md#qos-where-recuvmonsoons-limits-come-from) and add `#SBATCH --qos=cfd` (1-day limit). Use `-batch mesh,run` instead of `-batch run` if the job should also build the
mesh. Test on recuvzephyr first, using `--partition=debug`, fewer cores, and a short `--time`.

### Using the graphical interface

To set up a case interactively, connect with X forwarding (see the [MATLAB](#2-activate-matlab-on-the-cluster)
section for how to set this up), then run:

```bash
starccm+ -power -podkey "$(cat ~/.starccm_podkey)" -licpath 1999@flex.cd-adapco.com
```

Run large simulations as batch jobs, not in the graphical interface.

### STAR-CCM+ help

- **Help with STAR-CCM+ on the cluster** (setting up cases, running jobs): contact Ellington Smith,
  [elsm1726@colorado.edu](mailto:elsm1726@colorado.edu).
- [Guide for students running Simcenter STAR-CCM+](https://blogs.sw.siemens.com/simcenter/guide-for-students-to-run-simcenter-star-ccm-from-home-or-elsewhere/) (Siemens)
- [Siemens Support Center](https://support.sw.siemens.com/) (documentation and tutorials; Siemens account required)

## Agisoft Metashape

Agisoft Metashape Professional 2.3 is installed on **recuvzephyr only**. Access and licensing are managed by
Melissa Wagner. Email [melissa.wagner@colorado.edu](mailto:melissa.wagner@colorado.edu) to request access before
you use it.

Once you have access, start it with:

```bash
/opt/metashape-pro/metashape.sh
```

Metashape has a graphical interface, so connect with X forwarding (see the [MATLAB](#2-activate-matlab-on-the-cluster)
section for how to set this up). For help using Metashape, see the
[Agisoft Metashape user manuals](https://www.agisoft.com/downloads/user-manuals/).

## Docker

Docker is installed, but using it requires membership in the `docker` group. To request access, see
[Contact & support](contact.md).

## Python and conda

Miniconda is available to everyone. Create your own environments rather than installing into the shared base
environment. They are stored in your home directory:

```bash
conda create -n myenv python=3.12 numpy scipy
conda activate myenv
```

In a Slurm batch script, activate your environment before running Python:

```bash
source /opt/miniconda3/etc/profile.d/conda.sh
conda activate myenv
python my_script.py
```

## OpenDroneMap

`odm-submit` sends an ODM photogrammetry run to Slurm for you:

```bash
odm-submit -i /path/to/images -o /path/to/output                 # default: 16 CPUs, 64 GB, 4 hours
odm-submit -i ./images -o ./output -c 32 -m 128 -t 04:00:00     # 32 CPUs, 128 GB, 4 hours
odm-submit -i ./images -o ./output --odm-args "--feature-quality ultra"
```

Suggested resources by dataset size:

| Images | Options |
|---|---|
| Fewer than 50 | `-c 16 -m 64 -t 02:00:00` |
| 50–200 | `-c 32 -m 128 -t 04:00:00` |
| 200–500 | `-c 64 -m 256 -t 08:00:00` |
| More than 500 | `-c 96 -m 768 -t 12:00:00` (the per-user maximum) |

Results appear in your output directory: the orthomosaic in `odm_orthophoto/`, the point cloud in
`odm_georeferencing/`, the 3D model in `odm_texturing/`, and a PDF report in `odm_report/`.
Use `odm-status` to check on your runs.
