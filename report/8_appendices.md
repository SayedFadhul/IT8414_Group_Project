<!-- references -->

# Appendices

## Appendix A: Contribution statement

Group number: 3. Project title: Landfill Waste Sorting with Deep Learning.

Table: Contribution statement {#tab:contrib num=A1}

| Member name | Ali Haji | Mohamed Alradhi | Sayed Fadhul Hashem |
|---|---|---|---|
| **ID** | 202201868 | 202203673 | 202301830 |
| **Main responsibilities** | Setup, data download and checks, baseline CNN, MobileNetV2 base, learning-rate and batch-size tuning, error analysis, conclusion | EDA and near-duplicate search, learning curves, regularised CNN, MobileNetV2 head, dropout and augmentation tuning, Grad-CAM, prediction on any photo | Split and leakage checks, training function, MobileNetV2 fine-tuning, tuning table, final model, test-set evaluation, report assembly |
| **Report sections written** | 2.1, 2.2 (shared), 2.4, 4.3, 5.5, 6.1, 6.2, 6.5, 7 | 2.2 (shared), 2.3, 4.2, 4.4, 4.5, 5.1, 5.2, 6.3, 6.4 | Abstract, 1, 2.2 (shared), 3, 4.1, 4.6, 5.3, 5.4 |
| **Notebook cells written** | 1.0 setup, 2.0, 3.0 Figure 4, 5.1, 6.1 steps 1 and 2, 7.1, 9.2, 10.0 | 3.0 Figures 1, 2, 3 and 5 and the near-duplicate search, 5.3, 5.4 steps 1 to 3, 6.1 step 3, 7.2, 9.1, 9.3 | 1.0 install, 4.0, 5.2, 5.4 step 4, 6.2, 6.3, 7.0, 7.3, 7.4, model saving, 8.0 |
| **Presentation portion** | Slides 1 to 4 | Slides 5 to 8 | Slides 9 to 12 |
| **Agreed share (%)** | 33 | 33 | 34 |
| **Signature** | Ali | Mohamed | Sayed |

## Appendix B: Work log

Weekly log book entries. The figure numbers in the log are the notebook's. The full commit history is at https://github.com/SayedFadhul/IT8414_Group_Project/commits/main.

Table: Weekly work log {#tab:worklog num=B1}

| Week | Ali Haji | Mohamed Alradhi | Sayed Fadhul Hashem |
|---|---|---|---|
| 8 | Loaded the libraries, set the seed, data paths and 9 class names, downloaded the dataset and listed every photo with its class. | Exploratory data analysis: Figure 1: images per class. Figure 2: privacy check. Figure 3: photos of the same item taken twice (near-duplicate). | Split the photos 60/20/20 into training, validation and test, keeping near-duplicate pairs together. |
| 9 | Added TensorFlow and Keras to the setup and set the image size to 224 × 224 and the batch size to 32. | Wrote the learning-curve plot, which shows the loss and accuracy for each epoch and marks the best epoch. | Loaded the training and validation photos at 224 × 224 and wrote the training function, which scores each model on the validation set (accuracy and macro-F1). |
| 10 | Built the baseline CNN with four Conv2D and MaxPooling blocks, then Flatten and Dense layers, and checked its 1,421,129 parameters. | Used the learning curves to show that the baseline CNN overfits, then built a regularised CNN with augmentation, dropout and early stopping to fix it. | Trained both CNNs and compared them on the validation set. The regularised CNN did better than the baseline. |
| 11 | Started the MobileNetV2 model with ImageNet weights and a frozen base (still in progress). | Started the new head for MobileNetV2: GlobalAveragePooling, Dropout and a Dense layer for the 9 classes (still in progress). | Started fine-tuning the later layers of MobileNetV2 with a small learning rate (still in progress). |
| 12 | Added Figure 4 (one photo per class), tuned the learning rate and batch size of the baseline CNN and wrote the error analysis. | Added Figure 5 (background brightness), tuned the dropout rate and augmentation strength, and wrote Grad-CAM and the prediction on any photo. | Finished the two-step MobileNetV2 training, tuned class weights and fine-tune depth, chose the final model, saved the models and wrote the test-set evaluation. |
| 13 | Wrote the conclusion cell and report sections 2.1, 2.4, 4.3, 5.5, 6.1, 6.2, 6.5 and 7. | Wrote report sections 2.3, 4.2, 4.4, 4.5, 5.1, 5.2, 6.3 and 6.4. | Ran the final notebook on Colab, wrote the abstract and report sections 1, 3, 4.1, 4.6, 5.3 and 5.4, and put the report and slides together. |

## Appendix C: Sources adapted and what we changed

Documentation and examples our code draws on. Section numbers are the notebook's.

Table: Sources adapted {#tab:sources num=C1}

| Source | Used in | What we changed |
|---|---|---|
| N. Krawetz, "Kind of like that", difference hash | 3.0 near-duplicate search | Our own 256-bit version in NumPy that counts differing bits, with a 24-bit cut-off chosen by looking at the closest pairs |
| scikit-learn documentation, `StratifiedGroupKFold` | 4.0 split | Used twice, with 5 and then 4 folds, to make one 60/20/20 split instead of cross-validation |
| TensorFlow tutorial "Transfer learning and fine-tuning" | 6.1, 6.2, 7.3 | Image size 224 instead of 160, a Sequential model, a Rescaling layer instead of `preprocess_input`, Adam instead of RMSprop, and early stopping in both steps |
| Keras documentation, `BatchNormalization` | 6.2 | Every BatchNormalization layer frozen before fine-tuning, so it keeps its ImageNet averages |
| scikit-learn documentation, `compute_class_weight` | 7.3 | Balanced weights from the training labels only |
| scikit-learn metrics documentation | 8.0, 9.2 | Macro averages, ROC-AUC for each class against the rest, PR-AUC from one-hot labels, and the diagonal set to zero to list the most common mistakes |
| F. Chollet, Keras example "Grad-CAM class activation visualization" | 9.1, 9.3 | One function for both models, and the photo goes through the layers one by one because MobileNetV2 is a single layer inside our model |

## Appendix D: Additional figure

![Privacy check on six Cardboard (top) and six Paper (bottom) photos picked with a fixed seed (notebook 3.0).](figures/fig_privacy.jpg){#fig:privacy num=D1 width=6.3}
