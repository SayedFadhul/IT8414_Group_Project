# 5 Results

<!-- 5.1 and 5.2: Mohamed Alradhi. 5.3 and 5.4: Sayed Fadhul Hashem. 5.5: Ali Haji. -->

## 5.1 Training behaviour

The baseline overfits ([[fig:curves_cnn]]): its validation loss is lowest at epoch 4 and then climbs above 3 while the training loss keeps falling, and it ends at 0.941 training and 0.516 validation accuracy (gap 0.426). Augmentation, dropout and early stopping cut the gap to 0.074 and raise validation accuracy to 0.629 and macro-F1 from 0.502 to 0.608; training stopped at epoch 24 and kept the weights of epoch 19.

![Learning curves of the baseline CNN (top) and the regularised CNN (bottom). The red line marks the lowest validation loss (notebook 5.3 and 5.4).](figures/fig_curves_cnn.png){#fig:curves_cnn width=6.3}

MobileNetV2 reached about 0.65 validation accuracy after one frozen epoch, more than the regularised CNN ever did, and 0.781 after step 1 ([[fig:curves_mobilenet]]). Early on its validation accuracy is above its training accuracy, because training accuracy is measured with augmentation and dropout on. Fine-tuning raised it to 0.807 (macro-F1 0.807, gap 0.090), with the validation loss still falling.

![Learning curves of MobileNetV2 with a frozen base (top) and while fine-tuning (bottom) (notebook 6.3).](figures/fig_curves_mobilenet.png){#fig:curves_mobilenet width=6.3}

## 5.2 Hyperparameter experiment table

[[tab:tuning]] lists the 11 tuning runs and their starting models. A learning rate of 0.01 was too high: the loss stayed at 2.142 and the CNN predicted Plastic for every photo. A rate of 0.0001 overfitted less and raised macro-F1 to 0.558; batch size changed little. No dropout or augmentation change beat the regularised CNN's settings, partly because those runs stopped early on a noisy validation loss. Class weights did not help MobileNetV2. Unfreezing from layer 70 scored highest (0.810) and became the final model, though its lead of 0.003 is well inside the noise.

Table: Hyperparameter experiments on the validation set (notebook 7.4). Rows 1, 6 and 11 are the starting models, and each other row changes one setting. MobileNetV2 epochs are the fine-tuning epochs after 10 frozen ones. {#tab:tuning}

| Exp | Model | Parameter varied | Value | Epochs | Val acc | Val loss | Val macro-F1 | Observation |
|---|---|---|---|---|---|---|---|---|
| 1 | Baseline CNN | none | lr 0.001, batch 32 | 15 | 0.516 | 3.019 | 0.502 | Overfits (gap 0.426) |
| 2 | Baseline CNN | Learning rate | 0.01 | 15 | 0.194 | 2.142 | 0.036 | Stuck: predicts Plastic for every photo |
| 3 | Baseline CNN | Learning rate | 0.0001 | 15 | 0.561 | 1.260 | 0.558 | Slower, little overfitting (gap 0.076) |
| 4 | Baseline CNN | Batch size | 16 | 15 | 0.520 | 3.160 | 0.513 | Still overfits (gap 0.418) |
| 5 | Baseline CNN | Batch size | 64 | 15 | 0.555 | 2.166 | 0.541 | Still overfits (gap 0.357) |
| 6 | Regularised CNN | none | dropout 0.5, strength 0.1 | 24 | 0.629 | 1.050 | 0.608 | Best CNN (gap 0.074) |
| 7 | Regularised CNN | Dropout rate | 0.3 | 14 | 0.526 | 1.334 | 0.470 | Stopped early, lower |
| 8 | Regularised CNN | Dropout rate | 0.7 | 21 | 0.557 | 1.220 | 0.526 | Lower |
| 9 | Regularised CNN | Augmentation strength | 0.05 | 17 | 0.566 | 1.262 | 0.537 | Lower |
| 10 | Regularised CNN | Augmentation strength | 0.2 | 17 | 0.547 | 1.266 | 0.497 | Lower, smallest gap (0.022) |
| 11 | MobileNetV2 | none | from layer 100 | 5 | 0.807 | 0.492 | 0.807 | Gap 0.090 |
| 12 | MobileNetV2 | Class weights | balanced | 5 | 0.795 | 0.502 | 0.798 | No gain |
| 13 | MobileNetV2 | Fine-tune depth | from layer 70 | 5 | 0.811 | 0.475 | 0.810 | Highest: final model |
| 14 | MobileNetV2 | Fine-tune depth | from layer 130 | 5 | 0.792 | 0.542 | 0.791 | Lower |

## 5.3 Test-set performance

The test set was used once, after the final model was chosen ([[tab:test]]). The final model scored 0.823 ± 0.012 accuracy and 0.824 macro-F1, over four times the 0.195 of always predicting Plastic, with ROC-AUC 0.980 and PR-AUC 0.906. Its validation scores were 0.811 and 0.810, so choosing it on validation did not flatter it. The first MobileNetV2 run scored almost the same; both CNNs were far behind.

Table: Test-set results on 951 photos (notebook 8.0). Precision, recall and F1 are macro averages; MobileNetV2 train time covers both steps. {#tab:test}

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC | Params | Train time (s) |
|---|---|---|---|---|---|---|---|---|
| Always predict Plastic | 0.195 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Baseline CNN | 0.521 | 0.558 | 0.518 | 0.520 | 0.869 | 0.561 | 1,421,129 | 95 |
| Regularised CNN | 0.629 | 0.639 | 0.621 | 0.616 | 0.928 | 0.713 | 1,421,129 | 124 |
| MobileNetV2, from layer 100 | 0.820 | 0.822 | 0.832 | 0.823 | 0.979 | 0.902 | 2,269,513 | 124 |
| **Final: MobileNetV2, from layer 70** | **0.823** | **0.822** | **0.833** | **0.824** | **0.980** | **0.906** | **2,269,513** | **126** |

## 5.4 Confusion matrices and per-class results

Vegetation (F1 0.916) and Food Organics (0.908) are the easiest classes, and Miscellaneous Trash is the hardest (F1 0.707, recall 0.646) because it mixes unrelated items ([[tab:perclass]], [[fig:confusion]]). Paper has high recall (0.920) but the lowest precision (0.730): other items are often called Paper, which would put the wrong items into a paper stream. The baseline does this far more, calling 231 test photos Paper when only 100 are.

Table: Per-class test results of the final model (notebook 8.0) {#tab:perclass}

| Class | Test photos | Precision | Recall | F1 |
|---|---|---|---|---|
| Cardboard | 92 | 0.893 | 0.815 | 0.852 |
| Food Organics | 82 | 0.914 | 0.902 | 0.908 |
| Glass | 84 | 0.753 | 0.833 | 0.791 |
| Metal | 158 | 0.873 | 0.829 | 0.851 |
| Miscellaneous Trash | 99 | 0.780 | 0.646 | 0.707 |
| Paper | 100 | 0.730 | 0.920 | 0.814 |
| Plastic | 185 | 0.837 | 0.751 | 0.792 |
| Textile Trash | 63 | 0.761 | 0.810 | 0.785 |
| Vegetation | 88 | 0.853 | 0.989 | 0.916 |
| **Macro average** | **951** | **0.822** | **0.833** | **0.824** |

![Test-set confusion matrices of the baseline CNN (left) and the final model (right). Rows are the true classes and the diagonal holds the correct predictions (notebook 8.0).](figures/fig_confusion.png){#fig:confusion width=6.3}

## 5.5 Error analysis

The most common mistakes are Plastic called Glass (18 photos), Metal called Plastic (10), Plastic called Metal (9), Miscellaneous Trash called Textile Trash (8) and Cardboard called Paper (7). In [[fig:errors]] a clear plastic tray looks like glass, a glass jar seen from above shows mostly its lid, and a white cloth looks like paper; metal and plastic were also confused by every model in [@younis2024]. Seven of the twelve mistakes have confidence under 70%, so a low score could send a photo to a person to check.

![Twelve test photos the final model got wrong, picked at random, with the true class, the prediction and its confidence (notebook 9.2).](figures/fig_errors.jpg){#fig:errors width=6.3}
