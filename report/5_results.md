# 5 Results

<!-- 5.1 and 5.2: Mohamed Alradhi. 5.3 and 5.4: Sayed Fadhul Hashem. 5.5: Ali Haji. -->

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
