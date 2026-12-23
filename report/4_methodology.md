# 4 Methodology

<!-- 4.1 and 4.6: Sayed Fadhul Hashem. 4.2, 4.4 and 4.5: Mohamed Alradhi. 4.3: Ali Haji. -->

## 4.1 Overall workflow

[[fig:workflow]] shows our workflow, which follows the sections of the notebook. The test set is used only once, at the end.

![Project workflow. The numbers in brackets are the notebook sections.](figures/fig_workflow.png){#fig:workflow width=6.3}

## 4.2 Baseline model architecture

The baseline CNN in [[tab:baseline]] has four blocks. Each block is a 3 × 3 convolution with ReLU followed by 2 × 2 max pooling. The number of filters grows from 32 to 128 while the image shrinks from 224 to 12 pixels a side. Flatten turns the result into 18,432 values for a Dense layer of 64 units and a softmax output of 9 units. This Dense layer holds 1,179,712 of the 1,421,129 parameters.

Table: Baseline CNN layers (notebook 5.1) {#tab:baseline}

| Layer | Output shape | Parameters |
|---|---|---|
| Rescaling 1/255 | 224 × 224 × 3 | 0 |
| Block 1: Conv2D 32 filters, 3 × 3, ReLU, then MaxPooling 2 × 2 | 111 × 111 × 32 | 896 |
| Block 2: Conv2D 64 filters | 54 × 54 × 64 | 18,496 |
| Block 3: Conv2D 128 filters | 26 × 26 × 128 | 73,856 |
| Block 4: Conv2D 128 filters | 12 × 12 × 128 | 147,584 |
| Flatten | 18,432 | 0 |
| Dense 64, ReLU | 64 | 1,179,712 |
| Dense 9, softmax | 9 | 585 |
| **Total** | | **1,421,129** |

## 4.3 Improved model architectures

The regularised CNN is the same network with the augmentation of [[tab:preprocess]], dropout of 0.5 after Flatten, and early stopping. The transfer model in [[tab:transfer]] scales the photo to the range −1 to 1 and passes it through the MobileNetV2 base with ImageNet weights. A new head follows, made of global average pooling, dropout of 0.2 and a softmax layer of 9 units. In step 1 only the head's 11,529 parameters are trained. In step 2 the later layers of the base are also trained with a learning rate 100 times smaller, from layer 100 in our first run and from layer 70 in the final model.

Table: MobileNetV2 transfer model before fine-tuning (notebook 6.1) {#tab:transfer}

| Layer | Output shape | Parameters |
|---|---|---|
| Augmentation: flip, rotation, zoom | 224 × 224 × 3 | 0 |
| Rescaling 1/127.5, offset −1 | 224 × 224 × 3 | 0 |
| MobileNetV2 base, ImageNet weights, frozen | 7 × 7 × 1,280 | 2,257,984 |
| GlobalAveragePooling2D | 1,280 | 0 |
| Dropout 0.2 | 1,280 | 0 |
| Dense 9, softmax | 9 | 11,529 |
| **Total (trainable in step 1)** | | **2,269,513 (11,529)** |

## 4.4 Training configuration

All models use sparse categorical cross-entropy, the Adam optimiser with a learning rate of 0.001, and a batch size of 32. Fine-tuning uses a learning rate of 0.00001. The baseline trains for a fixed 15 epochs so that any overfitting shows. The other models use early stopping with a patience of 5 epochs and keep their best weights. The regularised CNN can train for up to 25 epochs, and MobileNetV2 for up to 10 with the frozen base and 5 more while fine-tuning. We trained on Google Colab with a T4 GPU and set seed 42 before building each model.

## 4.5 Hyperparameter tuning strategy

We tuned six hyperparameters, two for each model. These were the learning rate and batch size of the baseline, the dropout rate and augmentation strength of the regularised CNN, and the class weights and fine-tune depth of MobileNetV2. Trying every combination of three values would need 3^6^ = 729 runs, so we changed one hyperparameter at a time. Five of them got one value below and one above the starting value, and class weights were simply switched on, which makes 11 runs. All runs were compared on validation macro-F1, and the best MobileNetV2 run became the final model. With 950 validation photos a score can move by 1 to 2 points by chance, √(p(1 − p)/n), so we do not treat smaller differences as real.

## 4.6 Evaluation metrics and justification

Our main metric is macro-F1, the average of the F1 scores of the nine classes, where F1 = 2PR/(P + R). With macro-F1 a small class such as Textile Trash counts as much as Plastic, so a weak small class cannot hide behind a good accuracy. We also report precision and recall for each class, because the two errors cost different things. Low recall means recyclable material is buried, and low precision means a recycling stream gets the wrong material. Accuracy lets us compare with published work. ROC-AUC and PR-AUC show how well the predicted probabilities separate the classes, and confusion matrices show which classes are mixed up.
