# 3 Dataset and preprocessing

<!-- Section 3: Sayed Fadhul Hashem. -->

## 3.1 Dataset description

RealWaste [@single2023], [@uci2023] has 4,752 colour photos of waste received at the Whyte's Gully facility in Wollongong, Australia, each 524 × 524 pixels with one of nine material labels ([[tab:dataset]], [[fig:classes]]). The pixels are the only input features. The UCI page gives the licence as CC BY 4.0 but the archive's README says CC BY-NC-SA 4.0, so we follow the stricter terms: non-commercial academic use and no redistribution.

Table: Dataset summary {#tab:dataset}

| Item | Detail |
|---|---|
| Source | UCI Machine Learning Repository [@uci2023]; paper by the dataset's authors [@single2023] |
| Licence | CC BY-NC-SA 4.0 (archive README); CC BY 4.0 (UCI page) |
| Size | 4,752 JPEG photos, 524 × 524 × 3; 656.6 MB zip |
| Classes (photos) | Plastic 921, Metal 790, Paper 500, Miscellaneous Trash 495, Cardboard 461, Vegetation 436, Glass 420, Food Organics 411, Textile Trash 318 |
| Known limitations | One site; every item on the same light concrete floor; Miscellaneous Trash is a catch-all class; Australian packaging |

![One photo of each class, picked with a fixed seed (notebook 3.0).](figures/fig_classes.jpg){#fig:classes width=3.5}

## 3.2 Exploratory data analysis

Plastic has 921 photos and Textile Trash 318, a ratio of 2.9 to 1, and always predicting Plastic would already score 19.4% ([[fig:balance]]). This led to a stratified split, macro-F1 as the main metric and a class-weight experiment.

![Number of photos per class (notebook 3.0).](figures/fig_balance.png){#fig:balance width=5.0}

To find re-shots of the same item, we compared 256-bit difference hashes [@krawetz2013] of every pair of photos. No two photos are identical (the closest pair differs in 10 bits), and only two pairs differ in fewer than 24 bits, each one item photographed twice ([[fig:duplicates]]). Each pair is kept in one set, so the model is never tested on a photo it has effectively seen.

![The two near-duplicate pairs (top row), then the closest pairs that are different items (notebook 3.0).](figures/fig_duplicates.jpg){#fig:duplicates width=5.2}

The floor brightness around the items has class medians between 160 and 184 out of 255 with overlapping middle halves ([[fig:background]]). The background alone cannot separate the classes, but a model could still use the small differences, so Section 6.3 checks this with Grad-CAM. A privacy check of 12 Paper and Cardboard photos found nothing readable ([[fig:privacy]]).

![Background brightness per class: median and middle half of the photos (notebook 3.0).](figures/fig_background.png){#fig:background width=5.0}

## 3.3 Preprocessing pipeline

[[tab:preprocess]] lists each step and why we chose it. Every step uses a fixed rule, so no statistic is learned from the data and nothing can leak from the test set.

Table: Preprocessing steps (notebook 2.0, 4.0, 5.4 and 6.1) {#tab:preprocess}

| Step | What we did | Why |
|---|---|---|
| Integrity | Checked the zip's SHA-256 fingerprint, recounted the classes and read every pixel of every photo: 0 broken, all 524 × 524 RGB | Everyone uses the same files; nothing had to be removed |
| Encoding | Class names to the integers 0 to 8 in alphabetical order | Labels for sparse categorical cross-entropy |
| Resizing | 224 × 224 | MobileNetV2's ImageNet input size [@sandler2018]; the photos are square, so nothing is stretched |
| Scaling | Inside each model: divided by 255 (CNNs), mapped to −1 to 1 (MobileNetV2) [@tfpreprocess] | The range each model expects, from a fixed rule |
| Augmentation | Random flips in both directions, rotations up to 36°, zooms up to 10%, as layers inside the regularised CNN and MobileNetV2 | Changes training photos only; the photos are taken from above, so flips and turns look real |

## 3.4 Train, validation and test split

We split the data 60/20/20, the usual ratio for datasets under 10,000 samples [@week2]. The split is stratified because the classes are imbalanced, and grouped so that each near-duplicate pair stays in one set. scikit-learn's `StratifiedGroupKFold` [@sgkf] is applied twice: one of five folds becomes the test set, then one of the remaining four becomes the validation set. Every class's share in each set is within 0.1 percentage points of its overall share ([[tab:split]]). Seed 42 makes the split repeatable, and a fingerprint of the test-set file names (`e9c3df307b09`) confirms the same split on another computer with scikit-learn 1.9.1.

Table: Split sizes and class shares (% of each set, notebook 4.0) {#tab:split}

| Class | Training | Validation | Test | All |
|---|---|---|---|---|
| Cardboard | 9.7 | 9.7 | 9.7 | 9.7 |
| Food Organics | 8.6 | 8.7 | 8.6 | 8.6 |
| Glass | 8.8 | 8.8 | 8.8 | 8.8 |
| Metal | 16.6 | 16.6 | 16.6 | 16.6 |
| Miscellaneous Trash | 10.4 | 10.4 | 10.4 | 10.4 |
| Paper | 10.5 | 10.5 | 10.5 | 10.5 |
| Plastic | 19.4 | 19.4 | 19.5 | 19.4 |
| Textile Trash | 6.7 | 6.6 | 6.6 | 6.7 |
| Vegetation | 9.2 | 9.2 | 9.3 | 9.2 |
| **Photos** | **2,851 (60.0%)** | **950 (20.0%)** | **951 (20.0%)** | **4,752** |
