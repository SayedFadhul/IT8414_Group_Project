# 7 Conclusion and future work

<!-- Section 7: Ali Haji. -->

We classified landfill waste photos into nine materials with a stratified, grouped split and no leakage. Regularisation fixed the CNN's overfitting, and MobileNetV2 fine-tuned from layer 70 reached 0.823 accuracy and 0.824 macro-F1 on the held-out test set. Its weak points are Miscellaneous Trash, clear plastic against glass and too many items called Paper.

For future work we would:

1. test the model on photos taken in Bahrain, on other floors, before any real use;
2. collect more photos of clear plastic, glass and Miscellaneous Trash;
3. crop the item or vary the background in training, so the floor cannot be used;
4. repeat each tuning run with several seeds and report the mean and spread;
5. try EfficientNet, which scored higher on RealWaste [@younis2024], and compare its CPU speed.
