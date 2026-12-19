# Commands used

This file records the commands used to build the ten test disk images, in the order they were run. Every command is labelled by where it comes from:

Environment: Ubuntu 24.04.4 LTS virtual machine, user `vboxuser`, working directory `~/Desktop/forensics/lab`; `fdisk` from util-linux 2.39.3; `gdisk` 1.0.10.

---

## Part A — Baseline images (MBR and GPT)

### A1. Prerequisites
```bash
sudo apt update
sudo apt install fdisk gdisk parted e2fsprogs dosfstools ntfs-3g util-linux -y
mkdir forensics && cd forensics && mkdir lab && cd lab
```

### A2. Create two 4 GiB zero-filled images — Figs 4.1, 4.2
```bash
dd if=/dev/zero of=mbr_disk.img bs=1M count=4096
dd if=/dev/zero of=gpt_disk.img bs=1M count=4096
```

### A3. Attach as loop devices — Figs 4.3, 4.4 
```bash
sudo losetup -fP mbr_disk.img      # became /dev/loop10
sudo losetup -fP gpt_disk.img      # became /dev/loop11
losetup -a
```

### A4. Partition — Figs 4.5–4.8 
```bash
sudo fdisk /dev/loop10             # MBR, four primary partitions (interactive)
sudo parted /dev/loop11            # GPT, four partitions (interactive)
sudo fdisk -l /dev/loop10
sudo fdisk -l /dev/loop11
```
The resulting layout is shown in Figs 4.7 and 4.8:

| Partition | Start sector | Sectors | MBR (`/dev/loop10`) | GPT (`/dev/loop11`) |
|---|---|---|---|---|
| 1 | 2048 | 2,097,152 (1 GiB) | type 83 | Linux filesystem |
| 2 | 2,099,200 | 2,097,152 (1 GiB) | type 83 | Linux filesystem |
| 3 | 4,196,352 | 2,097,152 (1 GiB) | type 83 | Linux filesystem |
| 4 | 6,293,504 | 2,095,104 (MBR, 1023 MiB) / 1,906,688 (GPT, 931 MiB) | type 83 | Linux filesystem |

### A5. Format ext4 — Fig. 4.9 
```bash
sudo mkfs.ext4 /dev/loop10p1   # … p2, p3, p4
sudo mkfs.ext4 /dev/loop11p1   # … p2, p3, p4
lsblk -f
```

### A6. Mount — Figs 4.10–4.12 
```bash
mkdir -p mbr1 mbr2 mbr3 mbr4
mkdir -p gpt1 gpt2 gpt3 gpt4
sudo mount /dev/loop10p1 mbr1   # … p2→mbr2, p3→mbr3, p4→mbr4
sudo mount /dev/loop11p1 gpt1   # … p2→gpt2, p3→gpt3, p4→gpt4
lsblk
```

### A7. Embed the ground-truth files — Figs 4.13, 4.14 
```bash
# in ~/Desktop/forensics/lab/Evidence/
echo "Confidential TXT file" > evidence.txt    
# photo.jpeg, report.pdf and data.csv were placed in Evidence/ beforehand 
sudo cp Evidence/evidence.txt mbr1/    ; sudo cp Evidence/evidence.txt gpt1/
sudo cp Evidence/photo.jpeg   mbr2/    ; sudo cp Evidence/photo.jpeg   gpt2/
sudo cp Evidence/report.pdf   mbr3/    ; sudo cp Evidence/report.pdf   gpt3/
sudo cp Evidence/data.csv     mbr4/    ; sudo cp Evidence/data.csv     gpt4/
ls mbr1; ls mbr2; ls mbr3; ls mbr4     
```
Two `cp` attempts without `sudo` failed with *Permission denied* (visible in Figs 4.13 and 4.14); they were repeated with `sudo`.

### A8. Hash the ground truth — Figs 4.15, 4.16 
```bash
sha256sum mbr*/* > groundtruth_mbr_hashes.txt
sha256sum gpt*/* > groundtruth_gpt_hashes.txt
cat groundtruth_mbr_hashes.txt ; cat groundtruth_gpt_hashes.txt
```
The four `sha256sum: …/lost+found: Permission denied` lines in the figures are expected: `lost+found` is a directory and is root-only.

### A9. Flush, unmount, detach, hash the images — Figs 4.17–4.21 [H 121–131][S]
```bash
sync
sudo umount mbr1 mbr2 mbr3 mbr4
sudo umount gpt1 gpt2 gpt3 gpt4
sudo losetup -d /dev/loop10
sudo losetup -d /dev/loop11
sha256sum mbr_disk.img gpt_disk.img > images_hashes.txt
cat images_hashes.txt
```

### A10. Baseline verification in the forensic tools — Figs 4.22–4.25
Baseline partition structures were opened in Autopsy 4.22.1 and FTK 7.6.0.1605 SP3.

---

## Part B — Anti-forensic techniques

> **Source: dissertation Figures 4.26–4.70 only.** 

### B0. Cloning baselines — Figs 4.26–4.33
Each technique used its own copy of the baseline:
```bash
cp ~/Desktop/forensics/lab/mbr_disk.img hidden_mbr.img      # in …/lab/Hidden_partition
cp ~/Desktop/forensics/lab/gpt_disk.img hidden_gpt.img
cp ~/Desktop/forensics/lab/mbr_disk.img del_mbr.img         # in …/lab/deleted_partition
cp ~/Desktop/forensics/lab/gpt_disk.img del_gpt.img
cp ~/Desktop/forensics/lab/mbr_disk.img unalloc_mbr.img     # in …/lab/unalloc_partition
cp ~/Desktop/forensics/lab/gpt_disk.img unalloc_gpt.img
cp ~/Desktop/forensics/lab/mbr_disk.img manip_mbr.img       # in …/lab/manip_partition
cp ~/Desktop/forensics/lab/gpt_disk.img manip_gpt.img
```
Each clone was then attached with `sudo losetup -fP <image>`

| Image | Loop device | Image | Loop device |
|---|---|---|---|
| hidden_mbr.img | /dev/loop16 | hidden_gpt.img | /dev/loop17 |
| del_mbr.img | /dev/loop18 | del_gpt.img | /dev/loop19 |
| unalloc_mbr.img | /dev/loop20 | unalloc_gpt.img | /dev/loop21 |
| manip_mbr.img | /dev/loop23 | manip_gpt.img | /dev/loop24 |
| gap_mbr.img | /dev/loop16 | gap_gpt.img | /dev/loop17 |

### B1. Hidden partitions — Figs 4.34–4.38 
MBR — change partitions 1 and 2 to type `0` (Empty):
```bash
sudo fdisk /dev/loop16
#   t → 1 → 0 ; t → 2 → 0 ; w
sudo fdisk -l /dev/loop16
```
GPT — set attribute bits 62 and 63:
```bash
sudo sgdisk --attributes=1:set:62 /dev/loop17
sudo sgdisk --attributes=1:set:63 /dev/loop17
sudo sgdisk --attributes=2:set:63 /dev/loop17      # Fig. 4.38
sudo sgdisk -i 1 /dev/loop17
```

### B2. Deleted partitions with residual data — Figs 4.39–4.44
```bash
sudo fdisk /dev/loop18          # p ; d → 1 ; d → 2 ; w          (MBR)
sudo fdisk -l /dev/loop18
sudo gdisk /dev/loop19          # p ; d → 1 ; d → 2 ; w ; y       (GPT)
sudo fdisk -l /dev/loop19
```

### B3. Unallocated-space data hiding — Figs 4.45–4.57 
Delete partitions 2 and 4, zero the freed sectors, then write the four hidden files at fixed sector offsets.
```bash
sudo fdisk /dev/loop20        # d → 2 ; d → 4 ; w      (MBR)        |  sudo gdisk /dev/loop21 (GPT, same deletions, y)
# zero area 1 and area 2
sudo dd if=/dev/zero of=/dev/loop20 bs=512 seek=2099200 count=2097152 conv=notrunc status=progress
sudo dd if=/dev/zero of=/dev/loop20 bs=512 seek=6293504 count=2095104 conv=notrunc status=progress
# hide files
sudo dd if=unalloc_space_evidence/secret1.txt  of=/dev/loop20 bs=512 seek=2099200          conv=notrunc
sudo dd if=unalloc_space_evidence/secret2.csv  of=/dev/loop20 bs=512 seek=$((2099200+2048)) conv=notrunc
sudo dd if=unalloc_space_evidence/secret3.jpeg of=/dev/loop20 bs=512 seek=6293504          conv=notrunc
sudo dd if=unalloc_space_evidence/secret4.pdf  of=/dev/loop20 bs=512 seek=$((6293504+4096)) conv=notrunc
```
The GPT image used the identical `dd` commands with `of=/dev/loop21` (Figs 4.54–4.57).
File sizes copied (from `dd` output): secret1.txt 50 B · secret2.csv 72 B · secret3.jpeg 13,115 B · secret4.pdf 169,696 B.

### B4. Partition-table entry manipulation — Figs 4.58–4.61 
```bash
sudo dd if=/dev/zero of=/dev/loop23 bs=512 count=1  conv=notrunc    # MBR: first sector
sudo fdisk -l /dev/loop23
sudo dd if=/dev/zero of=/dev/loop24 bs=512 count=34 conv=notrunc    # GPT: first 34 sectors (17,408 B)
sudo gdisk -l /dev/loop24                                           # reports invalid main header, valid backup
```

### B5. Inter-partition gap data hiding — Figs 4.62–4.70 
`gap_mbr.img` and `gap_gpt.img` were new images (not clones): four primary partitions (1–3 = 800 MB, 4 = 1.3 GB) with two 200 MB gaps; evidence files in partitions 1–4 as in Part A; hashed; verified in Autopsy and FTK.
```bash
sudo dd if=inter_part_gap_Hidden_Evidence/secret1.txt  of=/dev/loop16 bs=512 seek=1642496          conv=notrunc status=progress
sudo dd if=inter_part_gap_Hidden_Evidence/secret2.csv  of=/dev/loop16 bs=512 seek=$((1642496+2048)) conv=notrunc status=progress
sudo dd if=inter_part_gap_Hidden_Evidence/secret3.jpeg of=/dev/loop16 bs=512 seek=3690496          conv=notrunc status=progress
sudo dd if=inter_part_gap_Hidden_Evidence/secret4.pdf  of=/dev/loop16 bs=512 seek=$((3690496+2048)) conv=notrunc status=progress
```
The GPT image used the same four commands with `of=/dev/loop17` (Figs 4.69, 4.70).

---

## Part C — Forensic analysis
Both tools were operated through their graphical interfaces; there are no commands. Screenshots of every result are in `screenshots/03-results/` (see `screenshots/INDEX.md`).
- FTK 7.6.0.1605 SP3, Autopsy 4.22.1
- Stage 1: automatic processing, no carving. Stage 2: examiner-directed carving.
