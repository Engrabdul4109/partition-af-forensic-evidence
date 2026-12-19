# Evidence and command log — partition-based anti-forensic techniques (MBR vs GPT)

Supporting material for:

> Abdulazeez, A., Danbatta, H., Boadi, P., 2026 *Evaluating the effectiveness of digital forensic tools in detecting partition-based anti-forensic techniques: A comparative analysis of MBR and GPT partitioning schemes.* Forensic Science International: Digital Investigation. https://zenodo.org/badge/DOI/10.5281/zenodo.25418243.svg)](https://doi.org/10.5281/zenodo.25418243)

The study compares FTK 7.6.0.1605 SP3 and Autopsy 4.22.1 on ten synthetic 4 GiB ext4 disk images (five partition-level anti-forensic techniques × MBR and GPT).

## What this repository is
A record of what was done, taken from the author's MSc dissertation (University of Portsmouth, 2026). It is **a command log and evidence archive, not an automated pipeline**: the commands were typed interactively and are documented, not scripted.

## Contents
| Path | What it holds |
|---|---|
| `commands-used.md` | Cleaned command log.|
| `ground-truth/` | The eight evidence files, three hash files and instructions for checking them |
| `screenshots/` | 135 figures: baseline construction, technique implementation, and FTK/Autopsy results for both stages (`INDEX.md` maps each file to its dissertation figure) |

## Not included
- The ten disk images (4 GiB each). They can be rebuilt from `commands-used.md`; the SHA-256 values of the two baselines are in `ground-truth/`.
- Examiner details. A server address, a student name/registration number and a local file path that appeared in some screenshots were blacked out (listed in `screenshots/INDEX.md`).

## Reproducing
Follow `commands-used.md` Part A, then Part B. Re-created images will not be byte-identical to the originals (ext4 UUIDs and timestamps differ), so compare partition tables, offsets and file hashes rather than whole-image hashes.

## Licence
MIT (see `LICENSE`) for text and documentation. Screenshots show third-party software (FTK, Autopsy) and are included for research documentation.

## How to cite
See `CITATION.cff`.
