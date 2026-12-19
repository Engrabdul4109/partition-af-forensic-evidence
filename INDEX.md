# Screenshot index

Every image is a figure from the MSc dissertation (University of Portsmouth, 2026) and the figure numbers below refer to that dissertation. Images were extracted from the submitted PDF, then (i) the FTK database server address in the title bar, (ii) the examiner name/registration number shown in extracted `data.csv` text, and (iii) a local Windows file path were blacked out. No other edits were made.


## `01-baseline-creation/` — Baseline construction and verification (thesis §4.2–4.3)

| File | Dissertation figure | Caption |
|---|---|---|
| `fig4-01.png` | Fig. 4.1 | Creation of MBR Baseline Disk image using dd Command |
| `fig4-02.png` | Fig. 4.2 | Creation of GPT Baseline Disk image using dd Command |
| `fig4-03.png` | Fig. 4.3 | Attaching MBR Disk Image to a Loop Device |
| `fig4-04.png` | Fig. 4.4 | Attaching GPT Disk Image to a Loop Device |
| `fig4-05.png` | Fig. 4.5 | Partitioning of MBR Disk Image using fdisk |
| `fig4-06.png` | Fig. 4.6 | Partitioning of GPT Disk Image using parted |
| `fig4-07.png` | Fig. 4.7 | Partitions Created on the MBR Disk Image |
| `fig4-08.png` | Fig. 4.8 | Partitions Created on the GPT Disk Image |
| `fig4-09.png` | Fig. 4.9 | Formatted ext File System on both MBR and GPT Disk Images |
| `fig4-10.png` | Fig. 4.10 | Mounting of MBR Partitions to separate temporary Directories |
| `fig4-11.png` | Fig. 4.11 | Mounting of GPT Partitions to separate temporary Directories |
| `fig4-12.png` | Fig. 4.12 | Confirmation of MBR and GPT Partition Mount Directories |
| `fig4-13.png` | Fig. 4.13 | Copying of Ground truth into MBR Partitions |
| `fig4-14.png` | Fig. 4.14 | Copying of Ground truth into GPT Partitions |
| `fig4-15.png` | Fig. 4.15 | Hashing of Ground truth in MBR Partitions |
| `fig4-16.png` | Fig. 4.16 | Hashing of Ground truth in GPT Partitions |
| `fig4-17.png` | Fig. 4.17 | Hashing MBR and GPT Disk Images |
| `fig4-18.png` | Fig. 4.18 | Unmounting MBR Partitions temporary Mount Points |
| `fig4-19.png` | Fig. 4.19 | Unmounting GPT Partitions temporary Mount Points |
| `fig4-20.png` | Fig. 4.20 | Detaching MBR Loop Device |
| `fig4-21.png` | Fig. 4.21 | Detaching GPT Loop Device |
| `fig4-22.png` | Fig. 4.22 | MBR Baseline Disk Partition Structure in Autopsy |
| `fig4-23.png` | Fig. 4.23 | GPT Baseline Disk Partition Structure in Autopsy |
| `fig4-24.png` | Fig. 4.24 | MBR Baseline Disk Partition Structure in FTK |
| `fig4-25.png` | Fig. 4.25 | GPT Baseline Disk Partition Structure in FTK |

## `02-technique-implementation/` — Anti-forensic technique implementation (thesis §4.4)

| File | Dissertation figure | Caption |
|---|---|---|
| `fig4-26.png` | Fig. 4.26 | Cloning of MBR Baseline Disk Image for Hidden Partition Anti-Forensic Technique |
| `fig4-27.png` | Fig. 4.27 | Cloning of GPT Baseline Disk Image for Hidden Partition Anti-Forensic Technique |
| `fig4-28.png` | Fig. 4.28 | Cloning of MBR Baseline Disk Image for Deleted Partition with Residual Data Anti-Forensic Technique |
| `fig4-29.png` | Fig. 4.29 | Cloning of GPT Baseline Disk Image for Deleted Partition with Residual Data Anti-Forensic Technique |
| `fig4-30.png` | Fig. 4.30 | Cloning of MBR Baseline Disk Image for Unallocated Space Data Hiding Anti-Forensic Technique |
| `fig4-31.png` | Fig. 4.31 | Cloning of GPT Baseline Disk Image for Unallocated Space Data Hiding Anti-Forensic Technique |
| `fig4-32.png` | Fig. 4.32 | Cloning of MBR Baseline Disk Image for Partition Table Entry Manipulation Anti-Forensic Technique |
| `fig4-33.png` | Fig. 4.33 | Cloning of GPT Baseline Disk Image for Partition Table Entry Manipulation Anti-Forensic Technique |
| `fig4-34a.png` | Fig. 4.34a | Hidden Partitions Anti-Forensic Technique on MBR Disk Image |
| `fig4-34b.png` | Fig. 4.34b | Hidden Partitions Anti-Forensic Technique on MBR Disk Image |
| `fig4-35.png` | Fig. 4.35 | Hidden Partitions Anti-Forensic Technique on MBR Disk Image |
| `fig4-36.png` | Fig. 4.36 | Output from fdisk Showing Empty Partition Type Implemented |
| `fig4-37.png` | Fig. 4.37 | Hidden Partitions Anti-Forensic Techniques on GPT Disk Image |
| `fig4-38.png` | Fig. 4.38 | Hidden Partitions Anti-Forensic Techniques on GPT Disk Image |
| `fig4-39a.png` | Fig. 4.39a | Querying Partition Table using fdisk on MBR Disk Image |
| `fig4-39b.png` | Fig. 4.39b | Querying Partition Table using fdisk on MBR Disk Image |
| `fig4-40.png` | Fig. 4.40 | Deleting Partition 1 and 2 on MBR Disk Image |
| `fig4-41.png` | Fig. 4.41 | Verifying Deleted Partitions on MBR Disk Image |
| `fig4-42.png` | Fig. 4.42 | Querying Partition Table using gdisk on GPT Disk Image |
| `fig4-43a.png` | Fig. 4.43a | Deleting Partition 1 and 2 on GPT Disk Image |
| `fig4-43b.png` | Fig. 4.43b | Deleting Partition 1 and 2 on GPT Disk Image |
| `fig4-44.png` | Fig. 4.44 | Verifying Deleted Partitions on GPT Disk Image |
| `fig4-45.png` | Fig. 4.45 | Querying Partition Table using fdisk on unalloc_mbr. img Disk Image |
| `fig4-46.png` | Fig. 4.46 | Deleting Partitions 2 and 4 on MBR Disk Image |
| `fig4-47.png` | Fig. 4.47 | Verifying Deleted Partitions on MBR Disk Image |
| `fig4-48.png` | Fig. 4.48 | Zeroing Unallocated area 1 on MBR Disk Image |
| `fig4-49.png` | Fig. 4.49 | Zeroing Unallocated area 2 on MBR Disk Image |
| `fig4-50.png` | Fig. 4.50 | Hiding Files in Unallocated area 1 on MBR Disk Image |
| `fig4-51.png` | Fig. 4.51 | Hiding Files in unallocated area 2 on MBR Disk Image |
| `fig4-52.png` | Fig. 4.52 | Querying Partition Table using gdisk on unalloc_gpt. img Disk Image |
| `fig4-53a.png` | Fig. 4.53a | Deleting Partitions 2 and 4 on GPT Disk Image |
| `fig4-53b.png` | Fig. 4.53b | Deleting Partitions 2 and 4 on GPT Disk Image |
| `fig4-54.png` | Fig. 4.54 | Zeroing Unallocated area 1 on GPT Disk Image |
| `fig4-55.png` | Fig. 4.55 | Zeroing Unallocated area 2 on GPT Disk Image |
| `fig4-56.png` | Fig. 4.56 | Hiding Files in Unallocated area 1 on GPT Disk Image |
| `fig4-57.png` | Fig. 4.57 | Hiding Data in Unallocated area 2 on GPT Disk Image |
| `fig4-58.png` | Fig. 4.58 | Overwriting Partition Table with Zeroes for Partition Table Manipulation on MBR Disk Image |
| `fig4-59.png` | Fig. 4.59 | Output from fdisk showing Partition Table does no longer exist |
| `fig4-60.png` | Fig. 4.60 | Overwriting Partition Table with Zeroes for Partition Table Manipulation on GPT Disk Image |
| `fig4-61a.png` | Fig. 4.61a | Output from gdisk alerting Damaged Partition Table |
| `fig4-61b.png` | Fig. 4.61b | Output from gdisk alerting Damaged Partition table |
| `fig4-61c.png` | Fig. 4.61c | Output from gdisk alerting Damaged Partition Table |
| `fig4-62.png` | Fig. 4.62 | Output from Autopsy showing Partition Table Structures of Inter-Partition Gap Data Hiding on MBR Disk Image |
| `fig4-63.png` | Fig. 4.63 | Output from FTK showing Partition Table Structures of Inter-Partition Gap Data Hiding on MBR Disk Image |
| `fig4-64a.png` | Fig. 4.64a | Writing Data into Inter-Partition Gap 1 on MBR Disk Image |
| `fig4-64b.png` | Fig. 4.64b | Writing Data into Inter-Partition Gap 1 on MBR Disk Image |
| `fig4-65.png` | Fig. 4.65 | Writing Data into Inter-Partition Gap 2 on MBR Disk Image |
| `fig4-66.png` | Fig. 4.66 | Writing Data into Inter-Partition Gap 2 on MBR Disk Image |
| `fig4-67.png` | Fig. 4.67 | Output from Autopsy showing Partition Table Structures of Inter-Partition Gap Data Hiding GPT Disk Image |
| `fig4-68.png` | Fig. 4.68 | Output from FTK showing Partition Table Structures of Inter-Partition Gap Data Hiding GPT Disk Image |
| `fig4-69.png` | Fig. 4.69 | Writing Data into Inter-Partition Gap 1 on GPT Disk Image |
| `fig4-70.png` | Fig. 4.70 | Writing Data into Inter-Partition Gap 2 on GPT Disk Image |

## `03-results/hidden-partitions/`

| File | Dissertation figure | Caption |
|---|---|---|
| `fig5-01a.png` | Fig. 5.1a | Stage 1 MBR Output of Hidden Partition Technique Disk Image in FTK |
| `fig5-01b.png` | Fig. 5.1b | Stage 1 MBR Output of Hidden Partition Disk Image in FTK |
| `fig5-02a.png` | Fig. 5.2a | Stage 1 MBR Output of Hidden Partition Disk Image in Autopsy |
| `fig5-02b.png` | Fig. 5.2b | Stage 1 MBR Output of Hidden Partition Disk Image in Autopsy |
| `fig5-03a.png` | Fig. 5.3a | Stage 1 GPT Output of Hidden Partition Disk Image in FTK |
| `fig5-03b.png` | Fig. 5.3b | Stage 1 GPT Output of Hidden Partition Disk Image in FTK |
| `fig5-04a.png` | Fig. 5.4a | Stage 1 GPT Output of Hidden Partition Disk Image in Autopsy |
| `fig5-04b.png` | Fig. 5.4b | Stage 1 GPT Output of Hidden Partition Disk Image in Autopsy |

## `03-results/deleted-partition-residual-data/`

| File | Dissertation figure | Caption |
|---|---|---|
| `fig5-05a.png` | Fig. 5.5a | Stage 1 MBR Output of Deleted Partition with Residual Data Disk Image in FTK |
| `fig5-05b.png` | Fig. 5.5b | Stage 1 MBR Output of Deleted Partition with Residual Data Disk Image in FTK |
| `fig5-06.png` | Fig. 5.6 | Stage 2 MBR Output of Deleted Partition with Residual Data Disk in FTK |
| `fig5-07.png` | Fig. 5.7 | Stage 1 MBR Output of Deleted Partition with Residual Data Disk Image in Autopsy |
| `fig5-08a.png` | Fig. 5.8a | Stage 2 MBR Output of Deleted Partition with Residual Data Disk Image in Autopsy |
| `fig5-08b.png` | Fig. 5.8b | Stage 2 MBR Output of Deleted Partition with Residual Data Disk Image in Autopsy |
| `fig5-09a.png` | Fig. 5.9a | Stage 1 GPT Output of Deleted Partition with Residual Data Disk Image in FTK |
| `fig5-09b.png` | Fig. 5.9b | Stage 1 GPT Output of Deleted Partition with Residual Data Disk Image in FTK |
| `fig5-09c.png` | Fig. 5.9c | Stage 1 GPT Output of Deleted Partition with Residual Data Disk Image in FTK |
| `fig5-10.png` | Fig. 5.10 | Stage 2 GPT Disk Image Output of Deleted Partition with Residual Data in FTK |
| `fig5-11.png` | Fig. 5.11 | Stage 1 GPT Output of Deleted Partition with Residual Data Disk Image in Autopsy |
| `fig5-12a.png` | Fig. 5.12a | Stage 2 GPT Output of Deleted Partition with Residual Data Disk Image in Autopsy |
| `fig5-12b.png` | Fig. 5.12b | Stage 2 GPT Output of Deleted Partition with Residual Data Disk Image in Autopsy |

## `03-results/unallocated-space-hiding/`

| File | Dissertation figure | Caption |
|---|---|---|
| `fig5-13a.png` | Fig. 5.13a | Stage 1 MBR Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-13b.png` | Fig. 5.13b | Stage 1 MBR Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-14a.png` | Fig. 5.14a | Stage 2 MBR Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-14b.png` | Fig. 5.14b | Stage 2 MBR Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-15a.png` | Fig. 5.15a | Stage 1 MBR Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-15b.png` | Fig. 5.15b | Stage 1 MBR Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-16a.png` | Fig. 5.16a | Stage 2 MBR Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-16b.png` | Fig. 5.16b | Stage 2 MBR Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-17a.png` | Fig. 5.17a | Stage 1 GPT Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-17b.png` | Fig. 5.17b | Stage 1 GPT Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-18a.png` | Fig. 5.18a | Stage 2 GPT Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-18b.png` | Fig. 5.18b | Stage 2 GPT Output of Unallocated Space Data Hiding Technique Disk Image in FTK |
| `fig5-19a.png` | Fig. 5.19a | Stage 1 GPT Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-19b.png` | Fig. 5.19b | Stage 1 GPT Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-20a.png` | Fig. 5.20a | Stage 2 GPT Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |
| `fig5-20b.png` | Fig. 5.20b | Stage 2 GPT Output of Unallocated Space Data Hiding Technique Disk Image in Autopsy |

## `03-results/partition-table-manipulation/`

| File | Dissertation figure | Caption |
|---|---|---|
| `fig5-21.png` | Fig. 5.21 | Stage 1 MBR Output of Partition Table Entry Manipulation Technique Disk Image in FTK |
| `fig5-22.png` | Fig. 5.22 | Stage 1 MBR Output of Partition Table Entry Manipulation Technique Disk Image in Autopsy |
| `fig5-23.png` | Fig. 5.23 | Stage 1 GPT Output of Partition Table Entry Manipulation Technique Disk Image in FTK |
| `fig5-24a.png` | Fig. 5.24a | Stage 1 GPT Output of Partition Table Entry Manipulation Technique Disk Image in Autopsy (name/registration number redacted) |
| `fig5-24b.png` | Fig. 5.24b | Stage 1 GPT Output of Partition Table Entry Manipulation Technique Disk Image in Autopsy |
| `fig5-24c.png` | Fig. 5.24c | Stage 1 GPT Output of Partition Table Entry Manipulation Technique Disk Image in Autopsy |
| `fig5-24d.png` | Fig. 5.24d | Stage 1 GPT Output of Partition Table Entry Manipulation Technique Disk Image in Autopsy (name/registration number redacted) |

## `03-results/inter-partition-gap-hiding/`

| File | Dissertation figure | Caption |
|---|---|---|
| `fig5-25.png` | Fig. 5.25 | Stage 1 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-26a.png` | Fig. 5.26a | Stage 2 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-26b.png` | Fig. 5.26b | Stage 2 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-27a.png` | Fig. 5.27a | Stage 1 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-27b.png` | Fig. 5.27b | Stage 1 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-28a.png` | Fig. 5.28a | Stage 2 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-28b.png` | Fig. 5.28b | Stage 2 MBR Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-29.png` | Fig. 5.29 | Stage 1 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-30a.png` | Fig. 5.30a | Stage 2 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-30b.png` | Fig. 5.30b | Stage 2 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in FTK |
| `fig5-31a.png` | Fig. 5.31a | Stage 1 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-31b.png` | Fig. 5.31b | Stage 1 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-32a.png` | Fig. 5.32a | Stage 2 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |
| `fig5-32b.png` | Fig. 5.32b | Stage 2 GPT Output of Inter-Partition Gap Data Hiding Technique Disk Image in Autopsy |

## Note on redactions

Redacted figures: Fig. 4.24, Fig. 4.25, Fig. 4.63, Fig. 4.68, Fig. 5.5a, Fig. 5.5b, Fig. 5.6, Fig. 5.9a, Fig. 5.9c, Fig. 5.10, Fig. 5.13b, Fig. 5.17a, Fig. 5.21, Fig. 5.22, Fig. 5.24a, Fig. 5.24d, Fig. 5.25, Fig. 5.26a, Fig. 5.26b, Fig. 5.29, Fig. 5.30a.

Figures 5.22, 5.24a and 5.24d are the only ones where content (rather than a server address) was covered.
