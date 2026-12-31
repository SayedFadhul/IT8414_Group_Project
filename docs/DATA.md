# Data: RealWaste

The dataset is not included because of its size (656.6 MB). The notebook downloads it on the first run.

## Source

- Name: RealWaste
- Dataset page: https://archive.ics.uci.edu/dataset/908/realwaste
- Download link: https://archive.ics.uci.edu/static/public/908/realwaste.zip
- Publisher: UCI Machine Learning Repository, doi: 10.24432/C5SS4G
- Authors: S. Single, S. Iranmanesh and R. Raad
- Photos taken at: the Whyte's Gully landfill, Wollongong, Australia

## Licence

CC BY-NC-SA 4.0, as given in the authors' README inside the zip. The UCI page lists CC BY 4.0, so we follow the stricter one. Our use is non-commercial and for study, we credit the authors, and we do not share the photos.

## Contents

4,752 colour photos, 524 × 524 pixels, in nine class folders:

| Class | Photos |
|---|---|
| Plastic | 921 |
| Metal | 790 |
| Paper | 500 |
| Miscellaneous Trash | 495 |
| Cardboard | 461 |
| Vegetation | 436 |
| Glass | 420 |
| Food Organics | 411 |
| Textile Trash | 318 |
| **Total** | **4,752** |

## Preparation script

The preparation script is sections 1.0 to 4.0 of the notebook, `IT8414_G3_Notebook.ipynb`. Nothing has to be downloaded by hand.

- Section 1.0 sets the paths. The data goes to `data/` on Colab and `../data/` on a PC.
- Section 2.0 downloads the zip, checks its SHA-256 fingerprint, unzips it, counts the classes and checks that every photo opens.
- Section 3.0 finds near-duplicates: the same item photographed twice.
- Section 4.0 splits the photos and loads them at 224 × 224 pixels.

Without internet, put `realwaste.zip` in the data folder first. Section 2.0 then only checks and unzips it.

## Split

| Set | Photos |
|---|---|
| Training (60%) | 2,851 |
| Validation (20%) | 950 |
| Test (20%) | 951 |

The split is stratified by class and keeps each near-duplicate pair in one set, with seed 42 and scikit-learn 1.9.1. The notebook prints the test-set fingerprint, which must be `e9c3df307b09`. The test photos are used only once, in section 8.0.
