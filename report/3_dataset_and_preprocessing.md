# 3 Dataset and preprocessing

<!-- Section 3: Sayed Fadhul Hashem. -->

## 3.1 Dataset description

RealWaste was published on the UCI Machine Learning Repository by [@+uci2023]. It has 4,752 colour photos of waste at the Whyte's Gully landfill in Wollongong, Australia. Each photo is 524 × 524 pixels and has one of nine material labels ([[fig:classes]]). The README inside the dataset gives the licence as CC BY-NC-SA 4.0, which allows non-commercial use. The UCI page lists the more open CC BY 4.0, so we follow the stricter one. The main limits of the dataset are that all photos come from one site with the same concrete floor, the Miscellaneous Trash class is a mix of many items, and the packaging is Australian.

![One photo of each class (notebook 3.0).](figures/fig_classes_strip.jpg){#fig:classes width=6.3}

## 3.2 Exploratory data analysis

Plastic has 921 photos and Textile Trash only 318, a ratio of 2.9 to 1, so always predicting Plastic would already score 19.4% ([[fig:balance]]). Because of this we stratified the split, chose macro-F1 as the main metric and tested class weights.

![Number of photos per class (notebook 3.0).](figures/fig_balance.png){#fig:balance width=5.2}

We also looked for the same item photographed twice. For every pair of photos we compared a 256-bit image fingerprint. No two photos are identical, and only two pairs are near-duplicates ([[fig:duplicates]]). Each pair is kept in the same set, so the model is not tested on a near-copy of a training photo.

![The two near-duplicate pairs and how many bits of their fingerprints differ (notebook 3.0).](figures/fig_duplicates_pairs.jpg){#fig:duplicates width=6.3}

Every photo shows the item on the same light concrete floor. The floor brightness is similar for every class, with medians from 160 to 184 out of 255 ([[fig:background]]). So the floor alone cannot tell the classes apart, but a model could still use it, and Section 6.3 checks this. A privacy check of 12 Paper and Cardboard photos found no readable names or addresses ([[fig:privacy]]).

![Background brightness per class: median and middle half of the photos (notebook 3.0).](figures/fig_background.png){#fig:background width=5.2}

## 3.3 Preprocessing pipeline

[[tab:preprocess]] lists each preprocessing step and why we chose it. Every step follows a fixed rule and learns nothing from the data, so nothing can leak from the test set.

Table: Preprocessing steps (notebook 2.0, 4.0, 5.4 and 6.1) {#tab:preprocess}

| Step | What we did | Why |
|---|---|---|
| Checking | Checked the zip's fingerprint, recounted the classes and opened every photo. None were broken | Makes sure everyone uses the same, complete files |
| Labels | Class names turned into the numbers 0 to 8 | Needed for sparse categorical cross-entropy |
| Resizing | 524 × 524 down to 224 × 224 pixels | The input size of MobileNetV2. The photos are square, so nothing is stretched |
| Scaling | Pixels divided by 255 for the CNNs and scaled to −1 to 1 for MobileNetV2, inside each model | The range each model expects |
| Augmentation | Random flips, small rotations and zooms, as layers inside the regularised CNN and MobileNetV2 | Gives the model more varied training photos. It is not applied to validation or test photos |

## 3.4 Train, validation and test split

We split the photos 60/20/20 into training, validation and test sets. The split is stratified because the classes are imbalanced, and grouped so that each near-duplicate pair stays in one set. We used scikit-learn's `StratifiedGroupKFold` twice, first to take out the test set and then the validation set. This gives 2,851 training, 950 validation and 951 test photos, and each class has almost the same share in every set. Seed 42 makes the split repeatable.
