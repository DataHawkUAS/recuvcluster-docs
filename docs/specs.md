# Hardware specifications

## recuvmonsoon — compute / archive server

| Component | Specification |
|---|---|
| Memory | 1 TB DDR4 ECC (16 × 64 GB) |
| CPU | 2 × AMD EPYC 7763, 64 cores each (128 cores total), up to 3.5 GHz |
| GPU | NVIDIA RTX A5000, 24 GB GDDR6 |
| Motherboard | Supermicro MBD H12DSI-N6-O |
| System disk | Samsung 990 Pro SSD, 4 TB (`/` and software installs only) |
| Data disks | 11 × Seagate Exos X18 18 TB enterprise HDD in RAID 5 (10 active + 1 hot spare), ~160 TB (147 TiB) usable, mounted at `/home` |

## recuvzephyr — test workstation

| Component | Specification |
|---|---|
| Memory | 128 GB DDR4 (4 × 32 GB), 2666 MHz |
| CPU | Intel Core i9-9900K, 8 cores / 16 threads, 3.6 GHz (up to 5.0 GHz) |
| GPU | NVIDIA Quadro P5000, 16 GB GDDR5X |
| Motherboard | ASUS ROG Maximus XI Hero |
| System disk | Samsung 990 Pro SSD, 4 TB (`/` and software installs only) |
| Data storage | ~4 TB volume mounted at `/home`, shared by all users (no redundancy; see [Directories & storage](storage.md#home-directory)) |

## recuvbackup — backup NAS

| Component | Specification |
|---|---|
| Total capacity | 18 TB |
