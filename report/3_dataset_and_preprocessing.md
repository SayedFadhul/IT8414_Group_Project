# 3 Dataset and preprocessing

<!-- Section 3: Sayed Fadhul Hashem. -->

## 3.1 Dataset description

RealWaste [@uci2023], published on the UCI Machine Learning Repository, consists of 4,752 colour images (524×524 pixels) of waste from the Whyte’s Gully landfill (Wollongong, Australia), each labelled with one of nine material types ([[fig:classes]]). The licence is CC BY-NC-SA 4.0 (non-commercial) according to its README file, however, the UCI website states CC BY 4.0. We use the more restrictive licence.

![One photo of each class (notebook 3.0). [[fig:balance]] shows how many photos each class has.](figures/fig_classes_strip.jpg){#fig:classes width=6.3}

## 3.2 Exploratory data analysis

Only 318 images relate to Textile Trash and 921 to Plastic, a 2.9:1 ratio. Therefore, always predicting ‘Plastic’ would achieve 19.4% accuracy ([[fig:balance]]). This is why stratified sampling was used, macro-F1 was selected as our primary evaluation measure and class weights were investigated.

![Number of photos per class (notebook 3.0).](figures/fig_balance.png){#fig:balance width=5.0}

We analysed all pairs of images (using 256-bit ‘fingerprints’) to identify items photographed twice. No two images are identical and only two pairs are close matches ([[fig:duplicates]]). Each pair is placed in the same set and therefore the model is not evaluated on an image close to one from the training set.

![The two near-duplicate pairs and how many bits of their fingerprints differ (notebook 3.0).](figures/fig_duplicates_pairs.jpg){#fig:duplicates width=5.5}

All images show a light concrete floor and the median brightness of the classes ranges from 160 to 184 (out of 255) ([[fig:background]]). Therefore, the floor alone cannot distinguish the classes, although a model may utilise it (Section 6.3). In a privacy check of 12 Paper and Cardboard images, we could not identify any names or addresses ([[fig:privacy]]).

![Background brightness per class: median and middle half of the photos (notebook 3.0).](figures/fig_background.png){#fig:background width=5.0}

## 3.3 Preprocessing pipeline

[[tab:preprocess]] shows the preprocessing steps and rationale. Each step adheres to a set procedure and does not learn from the data. Consequently, information cannot leak from the test set.

Table: Preprocessing steps (notebook 2.0, 4.0, 5.4 and 6.1) {#tab:preprocess}

| Step | What we did | Why |
|---|---|---|
| Checking | Checked the zip's fingerprint, counted the classes and opened every photo (none broken) | Makes sure everyone uses the same, complete files |
| Labels | Class names turned into the numbers 0 to 8 | Needed for sparse categorical cross-entropy |
| Resizing | 524 × 524 down to 224 × 224 pixels | The input size of MobileNetV2. The photos are square, so nothing is stretched |
| Scaling | Pixels divided by 255 for the CNNs and scaled to −1 to 1 for MobileNetV2, inside each model | The range each model expects |
| Augmentation | Random flips, rotations up to 36° and zooms up to 10% (strength 0.1), as layers inside the regularised CNN and MobileNetV2 | Gives more varied training photos. The photos are taken from above, so flipped and turned items still look real. Not applied to validation or test photos |

## 3.4 Train, validation and test split

The data was split 60/20/20 into 2,851, 950 and 951 images for training, validation and testing respectively. Stratified sampling was used as the classes are not balanced, therefore approximately the same proportion of each class is present in each set. Furthermore, the data was grouped so that each close-matching pair remains within the same set. Scikit-learn’s `StratifiedGroupKFold` was used twice, first to remove the test set and then the validation set (seed = 42 was used so that the same split is obtained each time).

As our smallest class (Textile Trash) only has 318 images, we selected a 20% test set (which contains 63 of these images). A 10% test set would only contain around 32 of them and so one or two errors would greatly affect its result. Again, 20% was used for the validation set as this set must select between our models and options. The remaining 60% (2,851 images) is still sufficient for training MobileNetV2 as this model is already pre-trained. Other data splits (for example 80/10/10) were not analysed as the test sets for these splits differ and so results could not be fairly compared.
