# 4 Methodology

<!-- 4.1 and 4.6: Sayed Fadhul Hashem. 4.2, 4.4 and 4.5: Mohamed Alradhi. 4.3: Ali Haji. -->

## 4.1 Overall workflow

[[fig:workflow]] shows the workflow, which follows the notebook's sections. The test set is opened only once, at the end.

![Project workflow. The numbers in brackets are the notebook sections.](figures/fig_workflow.png){#fig:workflow width=6.3}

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
