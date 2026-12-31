# 2 Background and related work

<!-- 2.1 and 2.4: Ali Haji. 2.2: all three members. 2.3: Mohamed Alradhi. -->

## 2.1 Application domain overview

Waste is generally visually assessed, weighed and manually sorted, requiring considerable work and being dependent on individuals’ judgement [@single2023]. A system where trucks unload could allow personnel to double-check waste classifications.

## 2.2 Review of related approaches

[[tab:published]] shows four studies which fine-tuned pre-trained convolutional neural networks (CNNs) for RealWaste. Miscellaneous Trash was found to be the most challenging class by [@+single2023] and all models of [@+younis2024] mixed up metal and plastic.

Table: Published results on RealWaste {#tab:published}

| Study | Best model | Data split | Result |
|---|---|---|---|
| [@+single2023] | Inception V3 | 80/20 split, separate test set | 89.19% test accuracy |
| [@+younis2024] | EfficientNet | 50/20/30 split | 96.31% test accuracy |
| [@+kumar2026] | ResNet101 | 70/15/15 split | 98.86% validation accuracy |
| [@+qohhar2026] | EfficientNet-B4 | 70/20/10 split, near-duplicates removed | 93.26% test accuracy |

The 89-99% results cannot be directly compared since the studies used different data divisions. [@+kumar2026] provided validation accuracy and only [@+qohhar2026] described a duplicate check. Also, accuracy (the main score) may mask poor performance for a particular class. We therefore retain near-duplicate images in one set, utilise the test data once and use macro-F1 as our primary evaluation measure, and Grad-CAM to analyse what the model focuses on.

## 2.3 Theoretical basis of the selected architectures

Small 3×3 filters are moved across an image in a convolutional layer. Each result is a weighted sum of an image patch and a bias term. The same filter is used at all positions and so our first layer (32 filters and 3 colour channels) only requires (3×3×3 + 1) × 32 = 896 parameters. ReLU (max(0, z)) allows only positive values through the network and facilitates good back-propagation in deep networks. Max-pooling retains the maximum value from 2×2 sections and halves both the height and width. Early blocks learn edges and coloured ‘blobs’ whilst later blocks learn textures and components of objects. Softmax then converts nine output values into probabilities.

Categorical cross-entropy (−log(probability of correct class)) is minimised during model training. As our class labels are the integers 0-8, we utilise the ‘sparse’ form of cross-entropy. Predictions are produced for each batch and then back-propagation (using the chain rule) determines the gradient of each model weight. Finally, an ‘optimiser’ updates these weights. Adam was selected as it can vary the ‘step’ size for each model weight, unlike standard gradient descent. Whilst training the model, random neurons are switched off (dropout) to prevent the model from relying on a small number of neurons.

MobileNetV2 [@sandler2018] is a mobile-friendly CNN. Depthwise convolutions process each ‘channel’ of an image independently and so it requires considerably fewer parameters than a standard CNN. For transfer learning, the ImageNet portion of MobileNetV2 is frozen and a new ‘head’ is trained. For fine-tuning, later layers of MobileNetV2 are also trained (with a small learning rate) to modify, rather than lose, the learnt information.

## 2.4 Justification of the chosen approach

Only 2,851 photographs were used to train a ‘from-scratch’ CNN. Therefore, we compared ‘from-scratch’ training with transfer learning. Larger models achieved better results ([[tab:published]]) but [@+single2023] achieved 88.15% with MobileNetV2, only around 1% lower than their best performing model. Our MobileNetV2 model contains just 2.3 million parameters and can be trained in around 2 minutes on a T4 GPU. It is small enough to run on an ordinary computer.
