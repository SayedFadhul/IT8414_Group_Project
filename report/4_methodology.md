# 4 Methodology

<!-- 4.1 and 4.6: Sayed Fadhul Hashem. 4.2, 4.4 and 4.5: Mohamed Alradhi. 4.3: Ali Haji. -->

## 4.1 Overall workflow

[[fig:workflow]] illustrates our working process (as described in the notebook). The test data is used once, at the end of the process.

![Project workflow. The numbers in brackets are the notebook sections.](figures/fig_workflow.png){#fig:workflow width=5.7}

## 4.2 Baseline model architecture

The baseline CNN ([[tab:baseline]]) comprises 4 blocks (3×3 convolution with ReLU followed by 2×2 max-pooling). Filters increase from 32 to 128 and the image is reduced from 224 to 12 pixels (per side). The output is then flattened and fed into a 64 unit ‘Dense’ layer and 9 unit softmax layer. 1,179,712 of the 1,421,129 model parameters are in this ‘Dense’ layer. It would require around 5.5 million parameters if only 3 blocks were used, therefore we use 4.

Table: Layers of the baseline CNN, and the two layers the regularised CNN adds (notebook 5.1 and 5.4) {#tab:baseline}

| Layer | Output shape | Parameters |
|---|---|---|
| Augmentation, regularised CNN only | 224 × 224 × 3 | 0 |
| Rescaling 1/255 | 224 × 224 × 3 | 0 |
| Block 1: Conv2D with 32 filters, max pooling | 111 × 111 × 32 | 896 |
| Block 2: Conv2D with 64 filters, max pooling | 54 × 54 × 64 | 18,496 |
| Block 3: Conv2D with 128 filters, max pooling | 26 × 26 × 128 | 73,856 |
| Block 4: Conv2D with 128 filters, max pooling | 12 × 12 × 128 | 147,584 |
| Flatten | 18,432 | 0 |
| Dropout 0.5, regularised CNN only | 18,432 | 0 |
| Dense 64, ReLU | 64 | 1,179,712 |
| Dense 9, softmax | 9 | 585 |
| **Total, the same for both CNNs** | | **1,421,129** |

## 4.3 Improved model architectures

The regularised CNN is based on the above model and includes the augmentation method from [[tab:preprocess]], 0.5 dropout prior to the large Dense layer and early stopping. The ‘transfer’ model ([[tab:transfer]]) normalises a photograph (between −1 and 1) and feeds it into the pre-trained (on ImageNet) MobileNetV2 ‘base’. The new ‘head’ includes global average pooling and 0.2 dropout prior to a 9-unit softmax layer. As the head is relatively small, the dropout rate is lower. Only the 11,529 parameters of the head are trained in Step 1. In Step 2, later layers of the base (from layer 100 in our initial run and from layer 70 in the final model) are also trained.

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

[[tab:config]] gives details of the training settings used and why. These are our initial values and Section 4.5 describes which settings we adjusted.

Table: Training configuration (notebook 5.2, 5.4 and 6.2) {#tab:config}

| Setting | Value | Why |
|---|---|---|
| Loss | Sparse categorical cross-entropy | Nine classes with whole-number labels |
| Optimiser | Adam | Adapts the step size of each weight |
| Learning rate | 0.001, and 0.00001 for fine-tuning | The Keras default for Adam. Fine-tuning uses 100 times less, so the learned features are adjusted and not lost |
| Batch size | 32 | The Keras default |
| Epochs, baseline CNN | 15, without early stopping | A fixed number, so any overfitting is visible |
| Epochs, regularised CNN | Up to 25 | Augmentation and dropout slow down learning |
| Epochs, MobileNetV2 | Up to 10 with the frozen base, then up to 5 for fine-tuning | It is already pretrained, so it needs fewer |
| Callback | Early stopping with patience 5, keeping the best weights (not for the baseline) | Stops when the validation loss no longer improves. It waits 5 epochs because this loss goes up and down |
| Hardware | Google Colab with a T4 GPU | One epoch takes seconds, against about a minute on a CPU |
| Seed | 42, set before building each model | Every run of a model starts from the same weights |

## 4.5 Hyperparameter tuning strategy

Six hyperparameters (two per model, see [[tab:ranges]]) were adjusted. They were altered one at a time and so each run represents the impact of one hyperparameter. 14 runs were carried out (including 3 initial runs), however all possible combinations would require 24. The MobileNetV2 model with best validation macro-F1 was selected as our final model. For n = 950 validation photographs, accuracy (p) can vary (by chance) by around 1-2 points due to √[p(1 − p)/n]. Therefore, we do not consider smaller variations to be significant.

Table: Tuned hyperparameters and the values we tried {#tab:ranges}

| Model | Hyperparameter | Starting value | Also tried | Why these values |
|---|---|---|---|---|
| Baseline CNN | Learning rate | 0.001 | 0.01 and 0.0001 | Ten times larger and smaller |
| Baseline CNN | Batch size | 32 | 16 and 64 | Half and double |
| Regularised CNN | Dropout rate | 0.5 | 0.3 and 0.7 | Weaker and stronger regularisation |
| Regularised CNN | Augmentation strength | 0.1 | 0.05 and 0.2 | Half and double |
| MobileNetV2 | Class weights | none | balanced | Do small classes need more weight? |
| MobileNetV2 | Fine-tune depth | from layer 100 | from layers 70 and 130 | More and fewer trained layers |

## 4.6 Evaluation metrics and justification

Our primary evaluation measure is macro-F1, the mean F1 value across 9 classes (F1 = 2PR/(P + R) where P and R are precision and recall). A poorly performing small class cannot ‘hide’ behind a good accuracy value as Textile Trash is given the same weight as Plastic. Precision and recall are also given for each class as the costs of these two errors differ. Poor recall results in recyclable material being buried and poor precision results in inappropriate material being sent to recycling. Accuracy is included as this measure is used in published work. ROC-AUC and PR-AUC indicate how well model outputs distinguish between classes and confusion matrices indicate which classes are confused.
