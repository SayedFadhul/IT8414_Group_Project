# Work log

Each member adds their own entries, in date order. Work done together on one computer is committed with the member who did it as the author. The commit history is the second record of who did what.

## Before Week 7 (to 31 Oct 2026)

| Date | Member | Work done | Evidence |
|---|---|---|---|
| 2026-10-30 | Sayed Fadhul Hashem | Created the GitHub repository | Commit 1c7c231 |
| 2026-10-30 | Sayed Fadhul Hashem | Read the project brief and marking sheet; planned the project: dataset (RealWaste), models (custom CNN and MobileNetV2 transfer learning), role split and timeline to 4 Jan 2027 | README.md |
| 2026-10-30 | Sayed Fadhul Hashem | Set up the repository structure: README, DATA.md, work log, sources log and notebook skeleton | Commit 46abb21 |
| 2026-10-30 | Sayed Fadhul Hashem | Organised the repository into folders: notebooks, docs, report and slides | Commit 632c27b |
| 2026-10-30 | Sayed Fadhul Hashem | Updated the role split: swapped Ali's and Mohamed's areas, and made each role one lead with the other two members as contributors | Commit 04dbe1b |
| 2026-10-30 | Sayed Fadhul Hashem | Downloaded RealWaste and ran first checks: 4,752 images, class counts match, all readable and 524 × 524, no exact duplicates; found near-duplicate photos to handle in the split | docs/DATA.md |
| 2026-10-30 | Sayed Fadhul Hashem | Wrote notebook section 2.0 (download with fingerprint check, image table, recount against the published counts) and the dataset-paths cell in 1.0 | Notebook 1.0 and 2.0 |
| 2026-10-30 | Sayed Fadhul Hashem | Installed Python 3.12 and a project environment on the demo PC; ran sections 1.0 and 2.0 there: 4,752 images, every class count matches | Notebook 2.0 outputs |
| 2026-10-30 | Sayed Fadhul Hashem | Rebalanced the roles: Mohamed now leads Grad-CAM (9.1) and the prediction-on-any-image cell (9.3); Ali leads transfer learning, error analysis and the conclusion | Commit 3276a90 |
| 2026-10-30 | Sayed Fadhul Hashem | Wrote section 3.0: Figure 1 class balance (2.9 to 1; majority baseline 19.4%) with the decisions it drives, and Figure 2 privacy check of Paper and Cardboard photos | Commit 5b02e2b |
| 2026-10-30 | Sayed Fadhul Hashem | Added the duplicate search and Figure 3 to 3.0: no identical files, 2 near-duplicate pairs (256-bit fingerprint, 24-bit cut-off checked by eye) | Notebook 3.0 |
| 2026-10-30 | Sayed Fadhul Hashem | Wrote the 4.0 split: stratified and grouped 60/20/20 (2,851 / 950 / 951), with leakage and balance checks (no group crosses sets; class shares within 0.1 points) and a test-set fingerprint | Notebook 4.0, docs/DATA.md |
| 2026-10-30 | Sayed Fadhul Hashem | Drafted report Section 1 (introduction) and Section 3 (dataset and preprocessing), with every number checked against the notebook outputs; items marked TO CONFIRM wait for the resizing, augmentation and contributor cells | report/1_introduction.md, report/3_dataset_and_preprocessing.md |

## Week 7 (1–5 Nov 2026)

| Date | Member | Work done | Evidence |
|---|---|---|---|

## Week 8 (8–12 Nov 2026)

| Date | Member | Work done | Evidence |
|---|---|---|---|
| 2026-11-10 | Sayed Fadhul Hashem | Rewrote and simplified notebook sections 1.0 to 4.0 in the style of the course labs: one setup cell with the imports and seed (Lab 5), a one-line download, the image table and bar labels built as in Lab 1, a comparison loop for near-duplicates as in Lab 2A, and shorter split checks; removed code that was not needed and added comments through every cell. Re-ran the notebook: every earlier result is unchanged (test-set fingerprint e9c3df307b09) | Notebook 1.0–4.0, docs/SOURCES.md |
| 2026-11-10 | Sayed Fadhul Hashem | Gave sections 1.0 to 4.0 owners for the next tasks: Ali Haji 1.0 and 2.0, Mohamed Alradhi 3.0, Sayed Fadhul Hashem 4.0; took the old role split out of the notebook, the README and the report notes | Commit 7c24f21, README.md |

## Week 11 (29 Nov – 3 Dec 2026)

| Date | Member | Work done | Evidence |
|---|---|---|---|
| 2026-11-30 | Ali Haji | Added TensorFlow and Keras to the 1.0 setup cell, with the image size (224 × 224) and the batch size (32) that every model uses | Notebook 1.0, docs/SOURCES.md |
| 2026-11-30 | Sayed Fadhul Hashem | Installed TensorFlow 2.21.0 and Keras 3.13.2 in the project environment on the PC; loaded the training and validation photos as arrays at 224 × 224 in 4.0 (the test photos are not loaded) | Notebook 4.0, docs/SOURCES.md |
| 2026-11-30 | Ali Haji | Wrote the baseline CNN (5.1): four Conv2D and MaxPooling blocks, then Flatten and two Dense layers; 1,421,129 parameters | Notebook 5.1, docs/SOURCES.md |
| 2026-11-30 | Sayed Fadhul Hashem | Wrote the training function (5.2): it trains any model with Adam (learning rate 0.001, batches of 32) and scores it on the validation set with accuracy and macro-F1 | Notebook 5.2, docs/SOURCES.md |
| 2026-11-30 | Mohamed Alradhi | Wrote the learning-curve plot (5.3): loss and accuracy per epoch for training and validation, with the lowest-validation-loss epoch marked | Notebook 5.3, docs/SOURCES.md |
| 2026-11-30 | Mohamed Alradhi | Wrote the regularised CNN (5.4): the baseline with augmentation, Dropout(0.5) and early stopping | Notebook 5.4, docs/SOURCES.md |
| 2026-11-30 | Sayed Fadhul Hashem | Set up the training runs of both CNNs from the same seed: the baseline for 15 epochs and the regularised CNN for up to 25 epochs with early stopping | Notebook 5.2 and 5.4 |
| 2026-11-30 | Ali Haji | Started the MobileNetV2 model (6.0–6.1): the ImageNet base without its head, frozen, with the photos augmented and scaled to −1..1 first | Notebook 6.0–6.1, docs/SOURCES.md |
| 2026-11-30 | Mohamed Alradhi | Added the new head to MobileNetV2 (6.1): GlobalAveragePooling2D, Dropout(0.2) and a Dense layer for the 9 classes | Notebook 6.1, docs/SOURCES.md |
| 2026-11-30 | Sayed Fadhul Hashem | Wrote the two-step training (6.2): the new head first, then fine-tuning of the base's later layers at a learning rate of 0.00001 | Notebook 6.2, docs/SOURCES.md |
| 2026-11-30 | Sayed Fadhul Hashem | Added the learning curves of both steps and a table comparing every model on the validation set (6.3), and a cell that saves the trained models | Notebook 6.3 |
| 2026-12-01 | Mohamed Alradhi | Raised early-stopping patience from 3 to 5, because the regularised CNN had stopped while its training loss was still falling; wrote the notes under the 5.3 and 5.4 curves: the baseline overfits after epoch 6, and the regularised CNN no longer overfits but underfits | Notebook 5.3–5.4 |
| 2026-12-01 | Sayed Fadhul Hashem | Ran the full training on the PC's CPU (about 30 minutes). Found that MobileNetV2's BatchNormalization layers were still training during fine-tuning, because in Keras 3 `fit` overrides the `training=False` argument; froze them explicitly and ran everything again. Validation accuracy / macro-F1: baseline CNN 0.497 / 0.487; regularised CNN 0.489 / 0.445; MobileNetV2 frozen 0.782 / 0.785; fine-tuned 0.819 / 0.822. Wrote the note under the 6.3 table | Notebook 5.3–6.3 outputs |

## Week 12 (6–10 Dec 2026)

| Date | Member | Work done | Evidence |
|---|---|---|---|
| 2026-12-07 | Ali Haji | Made the 1.0 setup cell also print the Python and library versions and whether a GPU is used, so another computer can check it has the same set-up | Notebook 1.0, docs/SOURCES.md |
| 2026-12-07 | Ali Haji | Added a corrupt-image check to 2.0 that opens every photo and reads all its pixels: no photo is unreadable, and all 4,752 are 524 × 524 colour (RGB) photos | Notebook 2.0, docs/SOURCES.md |
| 2026-12-07 | Mohamed Alradhi | Added the regularised CNN's layer table to 5.4: 1,421,129 parameters, the same as the baseline, because augmentation and dropout add none | Notebook 5.4 |
| 2026-12-07 | Sayed Fadhul Hashem | Added a first code cell that installs scikit-learn 1.9.1, so Colab makes the same split as the PC; ran the whole notebook on a Colab T4 GPU in about 10 minutes with no errors and the same split (test-set fingerprint e9c3df307b09) | Notebook 1.0, docs/SOURCES.md |
