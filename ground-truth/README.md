# Ground-truth files

This folder hold **original files ground-truth files**

| File | Embedded in | Size / first hash characters seen |
|---|---|---|
| `evidence.txt` | partition 1 (both schemes) | SHA-256 starts `b7efd51a` (Figs 4.15, 4.16) |
| `photo.jpeg` | partition 2 | SHA-256 starts `65ce32c1` |
| `report.pdf` | partition 3 | SHA-256 starts `f644f65e` |
| `data.csv` | partition 4 | SHA-256 starts `1023eee4` |
| `secret1.txt` | hidden by dd | 50 bytes (Figs 4.50, 4.56, 4.64a, 4.69) |
| `secret2.csv` | hidden by dd | 72 bytes |
| `secret3.jpeg` | hidden by dd | 13,115 bytes |
| `secret4.pdf` | hidden by dd | 169,696 bytes |
| `groundtruth_mbr_hashes.txt` | original from the lab | — |
| `groundtruth_gpt_hashes.txt` | original from the lab | — |
| `images_hashes.txt` | original from the lab | baseline images: `mbr_disk.img` starts `bd5a153b`, `gpt_disk.img` starts `8cbd7003` (Fig. 4.17) |

