<!-- landscape-start -->

# Appendices

## Appendix A: Contribution statement

Group number: 3. Project title: Landfill Waste Sorting with Deep Learning.

Table: Contribution statement {#tab:contrib num=A1}

| Member name | ID | Main responsibilities | Report sections written | Notebook cells written | Presentation portion | Agreed share (%) | Signature |
|---|---|---|---|---|---|---|---|
| Sayed Fadhul Hashem (leader) | 202301830 | Split and leakage checks, training function, MobileNetV2 training, tuning table and final model, test-set evaluation; repository, report assembly and submission | Abstract, 1, 3, 4.1, 4.6, 5.3, 5.4; 2.2 (shared) | 1.0 scikit-learn install; 4.0 split, leakage checks and photo loading; 5.2; 5.4 step 4; 6.2; 6.3; 7.0 helpers; 7.3; 7.4; model saving; 8.0 (both cells) | Slides 5 and 9 to 11 | 34 | |
| Ali Haji | 202201868 | Setup, data download and checks, baseline CNN, MobileNetV2 base, learning-rate and batch-size tuning, error analysis, conclusion | 2.1, 2.4, 4.3, 5.5, 6.1, 6.2, 6.5, 7; 2.2 (shared) | 1.0 setup; 2.0 download, photo table and broken-photo check; 3.0 Figure 4; 5.1; 6.1 steps 1 and 2; 7.1; 9.2 (both cells); 10.0 conclusion | Slides 1 to 4 and 12 | 33 | |
| Mohamed Alradhi | 202203673 | EDA and near-duplicate search, learning curves, regularised CNN, MobileNetV2 head, dropout and augmentation tuning, Grad-CAM, prediction on any photo | 2.3, 4.2, 4.4, 4.5, 5.1, 5.2, 6.3, 6.4; 2.2 (shared) | 3.0 Figures 1, 2, 3 and 5 and the near-duplicate search; 5.3; 5.4 steps 1 to 3; 6.1 step 3; 7.2; 9.1 (both cells); 9.3 | Slides 6 to 8 | 33 | |

The shares total 100%. By signing, each member confirms that this statement is accurate. The work log (Appendix B) and the repository's commit history are the evidence.

<!-- landscape-end -->

## Appendix B: Work log

The weekly log book, one row per member, from the week the data work started. The full commit history is at https://github.com/SayedFadhul/IT8414_Group_Project/commits/main.

Table: Weekly work log {#tab:worklog num=B1}

| Week | Ali Haji | Mohamed Alradhi | Sayed Fadhul Hashem |
|---|---|---|---|
| 8 (8 to 12 Nov) | Loads the libraries, sets the seed, data paths and 9 class names, downloads the dataset and lists every photo with its class. | Exploratory data analysis: Figure 1: images per class. Figure 2: privacy check. Figure 3: photos of the same item taken twice (near-duplicate). | Splits the photos 60/20/20 into training, validation and test, keeping near-duplicate pairs together. |
| 9 (15 to 19 Nov) | Added TensorFlow and Keras to the setup and set the image size to 224 × 224 and the batch size to 32. | Wrote the learning-curve plot, which shows the loss and accuracy for each epoch and marks the best epoch. | Loaded the training and validation photos at 224 × 224 and wrote the training function, which scores each model on the validation set (accuracy and macro-F1). |
| 10 (22 to 26 Nov) | Built the baseline CNN with four Conv2D and MaxPooling blocks, then Flatten and Dense layers, and checked its 1,421,129 parameters. | Used the learning curves to show that the baseline CNN overfits, then built a regularised CNN with augmentation, dropout and early stopping to fix it. | Trained both CNNs and compared them on the validation set. The regularised CNN did better than the baseline. |
| 11 (29 Nov to 3 Dec) | Started the MobileNetV2 model with ImageNet weights and a frozen base (still in progress). | Started the new head for MobileNetV2: GlobalAveragePooling, Dropout and a Dense layer for the 9 classes (still in progress). | Started fine-tuning the later layers of MobileNetV2 with a small learning rate (still in progress). |
| 12 (6 to 10 Dec) | Added Figure 4 (one photo per class), tuned the learning rate and batch size of the baseline CNN and wrote the error analysis. | Added Figure 5 (background brightness), tuned the dropout rate and augmentation strength, and wrote Grad-CAM and the prediction on any photo. | Finished the two-step MobileNetV2 training, tuned class weights and fine-tune depth, chose the final model, saved the models and wrote the test-set evaluation. |
| 13 (13 to 19 Dec) | Wrote the conclusion cell and report sections 2.1, 2.4, 4.3, 5.5, 6.1, 6.2, 6.5 and 7. | Wrote report sections 2.3, 4.2, 4.4, 4.5, 5.1, 5.2, 6.3 and 6.4. | Ran the final notebook on Colab, wrote the abstract and report sections 1, 3, 4.1, 4.6, 5.3 and 5.4, and put the report and slides together. |

## Appendix C: Sources adapted and what we changed

Every tutorial, documentation page and course example our code draws on. Section numbers are notebook sections.

Table: Sources adapted {#tab:sources num=C1}

| Source | Used in | What we changed |
|---|---|---|
| IT8414 Labs 1, 5 and 7, setup cells (imports, seed, `%pip`, GPU check) | 1.0 | Our own paths, class names and dataset fingerprint; scikit-learn pinned to 1.9.1 so Colab makes the same split; 224 × 224 photos instead of 64 × 64; every library version printed, with "GPU" or "CPU only" |
| IT8414 Lab 1, results table (`rows.append`, `pd.DataFrame`) and bar labels (`ax.text`) | 2.0 photo table; 3.0 Figure 1 | One row per photo instead of one per prediction; each bar label shows a class count and its share |
| IT8414 Lab 1, `Image.open(...).verify()` check of a download | 2.0 broken-photo check | Checks all 4,752 photos; `img.load()` instead of `verify()`, so every pixel is read; also counts sizes and colour modes |
| IT8414 Lab 5, "Quick look at the data" photo grid | 3.0 Figures 2, 3 and 4; 9.2 | Seeded samples (privacy check, one photo per class, wrong predictions) with file names, predictions and confidence as titles |
| N. Krawetz, difference hash (dHash) [@krawetz2013]; IT8414 Lab 2A nearest-neighbour loop | 3.0 near-duplicate search | Our own 256-bit version in NumPy; counts differing bits instead of Euclidean distance; keeps every pair under 30 bits; 24-bit cut-off chosen by looking at the closest pairs |
| matplotlib documentation, `Axes.barh` with `xerr` | 3.0 Figure 5 | Our own background measure (a 6-pixel frame of a 64 × 64 grey copy); bars show class medians, error bars the 25th to 75th percentile |
| scikit-learn documentation, `StratifiedGroupKFold` [@sgkf] | 4.0 split | Used twice (5 folds, then 4) to make one 60/20/20 split instead of cross-validation |
| IT8414 Lab 5, `load_images` | 4.0 photo loading | 224 × 224; pixels kept as whole numbers 0 to 255 and scaled inside each model; photos taken from our split |
| IT8414 Week 6 Colab code, CNN template | 5.1 baseline CNN | Four conv and pooling blocks for 224 × 224 photos instead of two for 64 × 64; 9 classes; a Rescaling layer first |
| IT8414 Lab 5, `run_experiment` and `plot_history` | 5.2, 5.3 | Integer labels with the sparse loss; learning rate, batch size and class weights as arguments; also reports validation macro-F1 and training time; the red line marks the lowest validation loss; whole-number epoch ticks |
| IT8414 Lab 5, `Dropout` and `EarlyStopping`; Week 5 slides, augmentation layers | 5.4 regularised CNN | One Dropout(0.5) after Flatten; patience 5; flips in both directions because the photos are taken from above; augmentation strength as a parameter |
| TensorFlow tutorial "Transfer learning and fine-tuning" [@tftransfer]; IT8414 Week 6 transfer learning cell | 6.1, 6.2, 7.3 | MobileNetV2 at 224 × 224 instead of 160 × 160, as a Sequential model; a Rescaling layer instead of `preprocess_input`; Adam instead of RMSprop; fine-tuning rate 0.00001; early stopping in both steps; fine-tuning from layers 70 and 130 tried as well as 100 |
| Keras documentation, `BatchNormalization` layer | 6.2 | Every BatchNormalization layer set to `trainable = False` before fine-tuning, so it keeps its ImageNet averages |
| IT8414 Weeks 8 and 9 labs: Lab 3 (random search on 8 runs) and Lab 4 (learning rates 0.01, 0.001, 0.0001) | 7.0 to 7.4 | A staged plan that changes one setting at a time instead of random combinations; every run becomes a table row; the final model is chosen on validation macro-F1 |
| scikit-learn `compute_class_weight`; Keras `Model.fit`, `class_weight` argument | 7.3 | Balanced weights from the training labels only, used in both MobileNetV2 steps |
| Keras guide "Save, serialize, and export models" | 7.0 saving; 9.3 | Both CNNs and the final model saved as `.keras` files; 9.3 loads the final model without training |
| scikit-learn metrics documentation [@sklearnmetrics] | 5.2, 8.0, 9.2 | Macro averages; ROC-AUC for each class against the rest; PR-AUC from one-hot labels; two confusion matrices side by side; the diagonal set to zero to list the most common mistakes |
| IT8414 Week 5 slides, noise of a score, √(p(1 − p)/n) | 7.0, 8.0 | n = 950 for differences between tuning runs and n = 951 for the test accuracy |
| F. Chollet, Keras example "Grad-CAM class activation visualization" [@kerasgradcam], after [@selvaraju2017] | 9.1, 9.3 | The photo goes through the layers one by one inside `GradientTape`, because MobileNetV2 is one nested layer of our model; the class score is taken before softmax from the last Dense layer; one function serves both models |
| Pillow documentation, `ImageOps.fit` | 9.3 | Any photo is cropped to a centred square and resized to 224 × 224 instead of being stretched |

## Appendix D: Additional figures

![Privacy check on six Cardboard (top) and six Paper (bottom) photos picked with a fixed seed (notebook 3.0).](figures/fig_privacy.jpg){#fig:privacy num=D1 width=6.3}

![Validation loss per epoch for each tuning run on the baseline CNN (top: learning rate, batch size) and the regularised CNN (bottom: dropout rate, augmentation strength) (notebook 7.1 and 7.2).](figures/fig_tuning_curves.png){#fig:tuning_curves num=D2 width=6.3}

![Prediction on a single photo with the saved final model, as used in the live demonstration: Metal_277.jpg, a test photo, is predicted Metal at 98.8% (notebook 9.3).](figures/fig_demo.jpg){#fig:demo num=D3 width=5.0}
