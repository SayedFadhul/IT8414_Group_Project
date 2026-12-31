# 5 Results

<!-- 5.1 and 5.2: Mohamed Alradhi. 5.3 and 5.4: Sayed Fadhul Hashem. 5.5: Ali Haji. -->

## 5.1 Training behaviour

The baseline over-fit the data ([[fig:curves_cnn]]). Validation loss was lowest at epoch 4 and then increased whilst training loss decreased. The final training and validation accuracies were 0.941 and 0.516 respectively. Regularisation decreased the difference in accuracies (from 0.426 prior to rounding) to 0.074 and increased both validation accuracy (to 0.629) and macro-F1 (from 0.502 to 0.608). Early stopping ended training at epoch 24 and weights from epoch 19 were used.

MobileNetV2 achieved around 0.65 validation accuracy after 1 epoch, higher than the best accuracy achieved by the regularised CNN, and 0.781 after step 1 ([[fig:curves_mobilenet]]). Initially, MobileNetV2’s validation accuracy was greater than its training accuracy as augmentation and dropout were only applied during training. Fine-tuning increased both MobileNetV2’s validation accuracy and macro-F1 to 0.807.

![Learning curves of the baseline CNN (top) and the regularised CNN (bottom). The red line marks the epoch with the lowest validation loss (notebook 5.3 and 5.4).](figures/fig_curves_cnn.png){#fig:curves_cnn width=5.1}

![Learning curves of MobileNetV2 with a frozen base (top) and while fine-tuning (bottom) (notebook 6.3).](figures/fig_curves_mobilenet.png){#fig:curves_mobilenet width=5.1}

## 5.2 Hyperparameter experiment table

With too high a learning rate (0.01), the CNN labelled all images as Plastic ([[tab:tuning]]). A learning rate of 0.0001 resulted in less over-fitting and macro-F1 was increased from 0.502 to 0.558. A batch size of 64 increased macro-F1 to 0.541, however both batch sizes still resulted in over-fitting. Neither changes to dropout nor augmentation improved upon the initial settings of the regularised CNN. Class weights did not assist MobileNetV2 as it was not disregarding the smaller classes. Fine-tuning from layer 70 produced the best result (0.810) and this model was selected. However, its 0.003 advantage over the next best model is within the range expected by chance.

Table: Hyperparameter experiments on the validation set (notebook 7.4) {#tab:tuning}

| Exp | Parameter varied | Value | Val. accuracy | Val. loss | Val. macro-F1 | Observation |
|---|---|---|---|---|---|---|
| >> Baseline CNN, starting from learning rate 0.001 and batch size 32 |
| 1 | None | starting values | 0.516 | 3.019 | 0.502 | Overfits, gap 0.426 |
| 2 | Learning rate | 0.01 | 0.194 | 2.142 | 0.036 | Predicts Plastic for every photo |
| 3 | Learning rate | 0.0001 | 0.561 | 1.260 | 0.558 | Little overfitting, gap 0.076 |
| 4 | Batch size | 16 | 0.520 | 3.160 | 0.513 | Still overfits, gap 0.418 |
| 5 | Batch size | 64 | 0.555 | 2.166 | 0.541 | Still overfits, gap 0.357 |
| >> Regularised CNN, starting from dropout 0.5 and augmentation strength 0.1 |
| 6 | None | starting values | 0.629 | 1.050 | 0.608 | Best CNN, gap 0.074 |
| 7 | Dropout rate | 0.3 | 0.526 | 1.334 | 0.470 | Lower, stopped at epoch 14 |
| 8 | Dropout rate | 0.7 | 0.557 | 1.220 | 0.526 | Lower, stopped at epoch 21 |
| 9 | Augmentation strength | 0.05 | 0.566 | 1.262 | 0.537 | Lower, stopped at epoch 17 |
| 10 | Augmentation strength | 0.2 | 0.547 | 1.266 | 0.497 | Lower, stopped at epoch 17 |
| >> MobileNetV2, starting from layer 100 and no class weights |
| 11 | None | starting values | 0.807 | 0.492 | 0.807 | Far above both CNNs, gap 0.090 |
| 12 | Class weights | balanced | 0.795 | 0.502 | 0.798 | No gain, gap 0.094 |
| **13** | **Fine-tune depth** | **from layer 70** | **0.811** | **0.475** | **0.810** | **Highest, final model** |
| 14 | Fine-tune depth | from layer 130 | 0.792 | 0.542 | 0.791 | Lower, fewest layers trained |

## 5.3 Test-set performance

Test data was analysed once, following selection of the final model ([[tab:test]]). The final model achieved 0.823 ± 0.012 accuracy, over 4x the 0.195 accuracy of always labelling images as Plastic, and 0.824 macro-F1. Both are similar to its 0.811 and 0.810 validation values. However, the initial run of MobileNetV2 was very similar to the final model and both CNNs achieved much lower values.

Table: Test-set results on 951 photos (notebook 8.0), with macro averages for precision, recall and F1 {#tab:test}

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC | Params | Train time (s) |
|---|---|---|---|---|---|---|---|
| Always predict Plastic | 0.195 | – | – | – | – | – | – | – |
| Baseline CNN | 0.521 | 0.558 | 0.518 | 0.520 | 0.869 | 0.561 | 1,421,129 | 95 |
| Regularised CNN | 0.629 | 0.639 | 0.621 | 0.616 | 0.928 | 0.713 | 1,421,129 | 124 |
| MobileNetV2, layer 100 | 0.820 | 0.822 | 0.832 | 0.823 | 0.979 | 0.902 | 2,269,513 | 124 |
| **MobileNetV2, layer 70 (final)** | **0.823** | **0.822** | **0.833** | **0.824** | **0.980** | **0.906** | **2,269,513** | **126** |

## 5.4 Confusion matrices and per-class results

Vegetation and Food Organics had the easiest classification (F1 = 0.916 and 0.908 respectively; [[fig:confusion]] and [[tab:perclass]]). The most challenging class was Miscellaneous Trash (F1 = 0.707 and recall = 0.646) as it includes a wide range of items. Paper has a high recall (0.920) but the lowest precision (0.730) and so many other items are labelled as Paper. The baseline labelled 231 test images as Paper, far more than the 100 which should be.

![Test-set confusion matrices of the baseline CNN (left) and the final model (right). Rows are the true classes, and the diagonal holds the correct predictions (notebook 8.0).](figures/fig_confusion.png){#fig:confusion width=6.3}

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

## 5.5 Error analysis

The most common errors were Plastic labelled as Glass (18 images), Metal as Plastic (10 images) and Plastic as Metal (9 images). In [[fig:errors]], a clear plastic tray appears as glass and a top-down view of a glass jar predominantly shows its lid. A white cloth appears as paper. Of the 12 errors shown, 7 had a confidence of less than 70%. Low confidence can therefore indicate some of these errors but not all.

![Twelve test photos the final model got wrong, picked at random, with the true class, the class the model called it and its confidence (notebook 9.2).](figures/fig_errors.jpg){#fig:errors width=6.3}
