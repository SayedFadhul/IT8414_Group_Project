# 7 Conclusion and future work

<!-- Section 7: Ali Haji. -->

We classified photos of landfill waste into nine materials without data leakage. Regularisation fixed the CNN's overfitting, and MobileNetV2 fine-tuned from layer 70 reached 0.823 accuracy and 0.824 macro-F1 on the test set. Its weak points are Miscellaneous Trash, clear plastic and items wrongly called Paper.

For future work we would:

1. test the model on photos taken in Bahrain before any real use
2. collect more photos of clear plastic, glass and Miscellaneous Trash
3. crop the item or change the background in training, so the floor cannot be used
4. repeat each tuning run with several seeds and report the average
5. try EfficientNet, which scored higher on RealWaste for [@+younis2024].
