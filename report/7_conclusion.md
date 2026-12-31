# 7 Conclusion and future work

<!-- Section 7: Ali Haji. -->

Images of landfill waste were classified into nine materials. Most of the over-fitting problem of the CNN was addressed by regularisation and MobileNetV2 (fine-tuned from layer 70) achieved 0.823 and 0.824 test set accuracy and macro-F1 respectively. MobileNetV2 struggles with Miscellaneous Trash, clear plastics and items incorrectly labelled as Paper.

Next, we would:

1. evaluate the model using images from Bahrain (prior to use)
2. collect further images of clear plastics, glass and Miscellaneous Trash
3. crop items and/or change their background when training the model (so that the floor cannot be used)
4. repeat each tuning run (with multiple ‘seeds’) and provide an average result
5. further train MobileNetV2 (as its validation loss was still decreasing) and attempt EfficientNet, the best model of [@+younis2024].
