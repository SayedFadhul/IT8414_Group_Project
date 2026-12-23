# 2 Background and related work

<!-- 2.1 and 2.4: Ali Haji. 2.2: all three members. 2.3: Mohamed Alradhi. -->

## 2.1 Application domain overview

Waste is still identified mostly by sight, by weighing and by hand sorting, which takes a lot of labour and depends on the person [@single2023]. A classifier where trucks unload could give staff a quick second opinion.

## 2.2 Review of related approaches

[[tab:published]] lists four studies on RealWaste. All of them fine-tune pretrained CNNs. Miscellaneous Trash was the hardest class for [@+single2023], and all the models of [@+younis2024] confused metal with plastic.

Table: Published results on RealWaste {#tab:published}

| Study | Best model | Protocol | Result |
|---|---|---|---|
| [@+single2023] | Inception V3 (MobileNetV2: 88.15%) | 80/20 training and validation, separate test set | 89.19% test accuracy |
| [@+younis2024] | EfficientNet | 50/20/30 split | 96.31% test accuracy |
| [@+kumar2026] | ResNet101 | 70/15/15 split | 98.86% validation accuracy |
| [@+qohhar2026] | EfficientNet-B4 | 70/20/10 split, near-duplicates removed | 93.26% test accuracy, macro-F1 0.938 |

The studies split the data in different ways, so their scores of 88% to 99% cannot be compared directly. [@+kumar2026] report validation accuracy, only [@+qohhar2026] describe a duplicate check, and the headline score is accuracy, which can hide a weak small class. So we keep near-duplicates in one set, use the test set only once, use macro-F1 as the main metric, and use Grad-CAM to check what the model looks at.

## 2.3 Theoretical basis of the selected architectures

A convolutional layer slides small filters, 3 × 3 in our CNN, over the image. Each output is the weighted sum of one patch plus a bias. The same filter is used at every position, so a layer needs only (F × F × C~in~ + 1) × K parameters, which is 896 in our first layer. ReLU, max(0, z), keeps positive values and passes gradients well in deep networks. Max pooling keeps the largest value in each 2 × 2 block and halves the height and width. The first blocks learn edges and colour blobs, and later blocks learn textures, object parts and whole objects. Softmax turns the nine final scores into probabilities.

Training minimises categorical cross-entropy, which is −log of the probability given to the true class. We use the sparse version because our labels are the integers 0 to 8. For each batch, the forward pass makes predictions, backpropagation uses the chain rule to find the gradient of every weight, and the Adam optimiser updates the weights. Dropout switches off random neurons during training so the network cannot depend on a few of them.

MobileNetV2 [@sandler2018] is a small network built for phones. Its blocks use depthwise convolutions, which filter each channel on its own, so it needs far fewer parameters than a normal CNN of the same depth. In transfer learning we freeze its ImageNet base and train a new head. In fine-tuning we then also train the later layers with a small learning rate.

## 2.4 Justification of the chosen approach

With only 2,851 training photos, a CNN trained from scratch has little data to learn from, so we compare it with transfer learning. Larger models scored higher in [[tab:published]], but [@+single2023] found MobileNetV2 only about one point behind their best model. Our MobileNetV2 model has only 2.3 million parameters, so it trains in about two minutes on a T4 GPU and is small enough to make predictions on an ordinary computer.
