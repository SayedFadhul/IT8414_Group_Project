# 4 Methodology

<!-- 4.1 and 4.6: Sayed Fadhul Hashem. 4.2, 4.4 and 4.5: Mohamed Alradhi. 4.3: Ali Haji. -->

## 4.1 Overall workflow

[[fig:workflow]] shows the workflow, which follows the notebook's sections. The test set is opened only once, at the end.

![Project workflow. The numbers in brackets are the notebook sections.](figures/fig_workflow.png){#fig:workflow width=6.3}

## 4.2 Baseline model architecture

The baseline CNN ([[tab:baseline]]) has four blocks of a 3 × 3 convolution with ReLU and 2 × 2 max pooling, which grow from 32 to 128 filters while the maps shrink from 224 to 12 pixels a side. Flatten turns the last maps into 18,432 values for a 64-unit ReLU layer and a 9-unit softmax output. That one dense layer holds 1,179,712 of the 1,421,129 parameters (83%).

Table: Baseline CNN (from `summary()` in notebook 5.1) {#tab:baseline}

| Layer | Output shape | Parameters |
|---|---|---|
| Rescaling (1/255) | 224 × 224 × 3 | 0 |
| Conv2D, 32 filters 3 × 3, ReLU | 222 × 222 × 32 | 896 |
| MaxPooling2D, 2 × 2 | 111 × 111 × 32 | 0 |
| Conv2D, 64 filters 3 × 3, ReLU | 109 × 109 × 64 | 18,496 |
| MaxPooling2D, 2 × 2 | 54 × 54 × 64 | 0 |
| Conv2D, 128 filters 3 × 3, ReLU | 52 × 52 × 128 | 73,856 |
| MaxPooling2D, 2 × 2 | 26 × 26 × 128 | 0 |
| Conv2D, 128 filters 3 × 3, ReLU | 24 × 24 × 128 | 147,584 |
| MaxPooling2D, 2 × 2 | 12 × 12 × 128 | 0 |
| Flatten | 18,432 | 0 |
| Dense, 64 units, ReLU | 64 | 1,179,712 |
| Dense, 9 units, softmax | 9 | 585 |
| **Total** | | **1,421,129** |

## 4.3 Improved model architectures

The regularised CNN adds the augmentation layers of [[tab:preprocess]], Dropout(0.5) after Flatten and early stopping to the same layers. The transfer model ([[tab:transfer]]) scales the augmented photo to −1 to 1, passes it through MobileNetV2's ImageNet base without its classifier and ends in a new head: global average pooling, Dropout(0.2) and a 9-unit softmax layer. It trains in two steps [@tftransfer]: first only the head's 11,529 parameters, then also the later layers of the base at a learning rate 100 times smaller (the last 54 of 154 layers in our first run, the last 84 in the final model). The BatchNormalization layers stay frozen to keep their ImageNet averages.

Table: MobileNetV2 transfer model (from `summary()` in notebook 6.1, before fine-tuning) {#tab:transfer}

| Layer | Output shape | Parameters |
|---|---|---|
| Augmentation: flip, rotation, zoom | 224 × 224 × 3 | 0 |
| Rescaling (1/127.5, offset −1) | 224 × 224 × 3 | 0 |
| MobileNetV2 base, ImageNet weights (frozen) | 7 × 7 × 1,280 | 2,257,984 |
| GlobalAveragePooling2D | 1,280 | 0 |
| Dropout, 0.2 | 1,280 | 0 |
| Dense, 9 units, softmax | 9 | 11,529 |
| **Total (trainable in step 1)** | | **2,269,513 (11,529)** |

## 4.4 Training configuration

[[tab:config]] gives the settings. The baseline trains for a fixed 15 epochs without early stopping so any overfitting shows. The seed fixes the split and starting weights, but GPU training is not fully repeatable, so re-runs can differ by a few points.

Table: Training configuration {#tab:config}

| Setting | Value |
|---|---|
| Loss | Sparse categorical cross-entropy (labels 0 to 8) |
| Optimiser | Adam, learning rate 0.001; 0.00001 for fine-tuning |
| Batch size | 32 |
| Epochs | Baseline 15; regularised CNN up to 25; MobileNetV2 up to 10, then up to 5 |
| Callbacks | `EarlyStopping` on validation loss, patience 5, best weights restored (all models except the baseline) |
| Input | 224 × 224 RGB photos, pixels 0 to 255, scaled inside each model |
| Hardware | Google Colab, NVIDIA T4 GPU |
| Software | Python 3.13.18, TensorFlow 2.22.0, Keras 3.15.1, scikit-learn 1.9.1 |
| Seed | 42, set with `keras.utils.set_random_seed` before building each model |

## 4.5 Hyperparameter tuning strategy

We tuned six hyperparameters, two per model, with a staged plan. A full grid of three values each would need 3^6^ = 729 runs, so each hyperparameter moved one step below and above its current value with the rest fixed: learning rate and batch size on the baseline, dropout and augmentation strength on the regularised CNN, and class weights and fine-tune depth on MobileNetV2 ([[tab:tuning]]). The 11 runs were judged on validation macro-F1, and the best MobileNetV2 run became the final model. With 950 validation photos a score moves 1 to 2 points by chance, √(p(1 − p)/n) [@week5], so smaller differences are not treated as real.

## 4.6 Evaluation metrics and justification

Macro-F1, the mean of the nine per-class F1 scores (F1 = 2PR/(P + R)), is our main metric: Textile Trash (6.6% of the test set) counts as much as Plastic (19.5%), so a weak small class cannot hide behind good accuracy [@sklearnmetrics]. [[tab:metrics]] gives the reason for each metric.

Table: Metrics and why we report them {#tab:metrics}

| Metric | Why it suits this problem |
|---|---|
| Macro precision, recall and F1 | Every class counts the same, whatever its size |
| Per-class precision and recall | The two errors cost different things: low recall for a recyclable class buries material, low precision contaminates a recycling stream |
| Accuracy with the majority baseline | Comparison with published work and with always predicting Plastic (19.5% of the test set) |
| ROC-AUC (each class against the rest) | How well the probabilities separate each class from the others, at any cut-off |
| PR-AUC (average precision) | More affected than ROC-AUC by mistakes on small classes |
| Confusion matrix | Which classes are mixed up, for the error analysis |
