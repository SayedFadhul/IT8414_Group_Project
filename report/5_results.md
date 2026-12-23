# 5 Results

<!-- 5.1 and 5.2: Mohamed Alradhi. 5.3 and 5.4: Sayed Fadhul Hashem. 5.5: Ali Haji. -->

## 5.1 Training behaviour

The baseline overfits ([[fig:curves_cnn]]). Its validation loss is lowest at epoch 4 and then rises while the training loss keeps falling, and it ends with 0.941 training and 0.516 validation accuracy. Regularisation cut the gap between them from 0.426 to 0.074 and raised validation accuracy to 0.629 and macro-F1 from 0.502 to 0.608. Early stopping ended training at epoch 24 and kept the weights of epoch 19.

MobileNetV2 reached about 0.65 validation accuracy after its first epoch, which is higher than the regularised CNN ever reached, and 0.781 after step 1 ([[fig:curves_mobilenet]]). At first its validation accuracy is above its training accuracy, because augmentation and dropout are only active during training. Fine-tuning raised validation accuracy and macro-F1 to 0.807.

![Learning curves of the baseline CNN (top) and the regularised CNN (bottom). The red line marks the epoch with the lowest validation loss (notebook 5.3 and 5.4).](figures/fig_curves_cnn.png){#fig:curves_cnn width=6.2}

![Learning curves of MobileNetV2 with a frozen base (top) and while fine-tuning (bottom) (notebook 6.3).](figures/fig_curves_mobilenet.png){#fig:curves_mobilenet width=6.2}

## 5.2 Hyperparameter experiment table

A learning rate of 0.01 was too high, and the CNN predicted Plastic for every photo ([[tab:tuning]]). A rate of 0.0001 overfitted less and raised macro-F1 from 0.502 to 0.558, and a batch of 64 raised it to 0.541, but both batch sizes still overfitted. No dropout or augmentation change beat the regularised CNN's starting settings, and class weights did not help MobileNetV2. Fine-tuning from layer 70 scored highest with 0.810, so it became the final model, although its lead of 0.003 is within the chance range.

Table: Hyperparameter experiments on the validation set (notebook 7.4). Rows 1, 6 and 11 are the starting models. {#tab:tuning}

| Exp | Model | Parameter varied | Value | Val acc | Val loss | Val macro-F1 | Observation |
|---|---|---|---|---|---|---|---|
| 1 | Baseline CNN | none | lr 0.001, batch 32 | 0.516 | 3.019 | 0.502 | Overfits, gap 0.426 |
| 2 | Baseline CNN | Learning rate | 0.01 | 0.194 | 2.142 | 0.036 | Predicts Plastic for every photo |
| 3 | Baseline CNN | Learning rate | 0.0001 | 0.561 | 1.260 | 0.558 | Little overfitting, gap 0.076 |
| 4 | Baseline CNN | Batch size | 16 | 0.520 | 3.160 | 0.513 | Still overfits |
| 5 | Baseline CNN | Batch size | 64 | 0.555 | 2.166 | 0.541 | Still overfits |
| 6 | Regularised CNN | none | dropout 0.5, strength 0.1 | 0.629 | 1.050 | 0.608 | Best CNN, gap 0.074 |
| 7 | Regularised CNN | Dropout rate | 0.3 | 0.526 | 1.334 | 0.470 | Lower |
| 8 | Regularised CNN | Dropout rate | 0.7 | 0.557 | 1.220 | 0.526 | Lower |
| 9 | Regularised CNN | Augmentation strength | 0.05 | 0.566 | 1.262 | 0.537 | Lower |
| 10 | Regularised CNN | Augmentation strength | 0.2 | 0.547 | 1.266 | 0.497 | Lower |
| 11 | MobileNetV2 | none | from layer 100 | 0.807 | 0.492 | 0.807 | Gap 0.090 |
| 12 | MobileNetV2 | Class weights | balanced | 0.795 | 0.502 | 0.798 | No gain |
| 13 | MobileNetV2 | Fine-tune depth | from layer 70 | 0.811 | 0.475 | 0.810 | Highest, final model |
| 14 | MobileNetV2 | Fine-tune depth | from layer 130 | 0.792 | 0.542 | 0.791 | Lower |

## 5.3 Test-set performance

The test set was used once, after the final model was chosen ([[tab:test]]). The final model scored 0.823 ± 0.012 accuracy, more than four times the 0.195 of always predicting Plastic, and 0.824 macro-F1. Both are close to its validation scores of 0.811 and 0.810. The first MobileNetV2 run scored almost the same, and both CNNs were far behind.

Table: Test-set results on 951 photos (notebook 8.0). Precision, recall and F1 are macro averages. {#tab:test}

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC | Params | Train time (s) |
|---|---|---|---|---|---|---|---|
| Always predict Plastic | 0.195 | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Baseline CNN | 0.521 | 0.558 | 0.518 | 0.520 | 0.869 | 0.561 | 1,421,129 | 95 |
| Regularised CNN | 0.629 | 0.639 | 0.621 | 0.616 | 0.928 | 0.713 | 1,421,129 | 124 |
| MobileNetV2, from layer 100 | 0.820 | 0.822 | 0.832 | 0.823 | 0.979 | 0.902 | 2,269,513 | 124 |
| **Final: MobileNetV2, from layer 70** | **0.823** | **0.822** | **0.833** | **0.824** | **0.980** | **0.906** | **2,269,513** | **126** |

## 5.4 Confusion matrices and per-class results

Vegetation and Food Organics are the easiest classes, with F1 scores of 0.916 and 0.908 ([[tab:perclass]], [[fig:confusion]]). Miscellaneous Trash is the hardest, with F1 0.707 and recall 0.646, because it mixes many different items. Paper has a high recall of 0.920 but the lowest precision of 0.730, so other items are often called Paper. The baseline does this much more, calling 231 test photos Paper when only 100 are.

Table: Per-class test results of the final model (notebook 8.0) {#tab:perclass}

| Class | Test photos | Precision | Recall | F1 |
|---|---|---|---|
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

![Test-set confusion matrices of the baseline CNN (left) and the final model (right). Rows are the true classes, and the diagonal holds the correct predictions (notebook 8.0).](figures/fig_confusion.png){#fig:confusion width=6.3}

## 5.5 Error analysis

The most common mistakes are Plastic called Glass (18 photos), Metal called Plastic (10), Plastic called Metal (9), Miscellaneous Trash called Textile Trash (8) and Cardboard called Paper (7). In [[fig:errors]] a clear plastic tray looks like glass, a glass jar seen from above shows mostly its lid, and a white cloth looks like paper. Seven of these twelve mistakes have a confidence under 70%, so a low confidence could be used to send a photo to a person to check.

![Twelve test photos the final model got wrong, picked at random, with the true class, the class the model called it and its confidence (notebook 9.2).](figures/fig_errors.jpg){#fig:errors width=6.3}
