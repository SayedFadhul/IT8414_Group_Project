# 6 Discussion

<!-- 6.1, 6.2 and 6.5: Ali Haji. 6.3 and 6.4: Mohamed Alradhi. -->

## 6.1 Interpretation of results against the objectives

All four objectives were met. The split leaked nothing, six hyperparameters were tuned on three models, and the final model's test scores are close to its validation scores, so tuning did not overfit the validation set. Grad-CAM and the error analysis show where it fails and suggest why.

## 6.2 Model comparison and deployment recommendation

Transfer learning made the largest difference: every MobileNetV2 run scored about 0.80 on validation, against 0.608 for the best CNN, because the CNN must learn edges and textures from 2,851 photos while MobileNetV2 starts from features learned on 1.2 million ImageNet photos. Regularisation still raised the CNN's test macro-F1 from 0.520 to 0.616, while tuning mattered less (largest gain 0.056, learning rate 0.0001).

We would deploy the final model: it has the best test macro-F1, recall of at least 0.646 in every class and only 2.3 million parameters, so it trains in about two minutes on a T4 GPU and suits an ordinary computer [@kerasapps]. Its lead over the first MobileNetV2 run is within the noise, so either would serve.

## 6.5 Ethical, privacy and bias considerations

The Paper class contains envelopes and letters. Nothing was readable in our 12-photo check, but a sharper camera could capture names and addresses, so photos should be kept only as long as needed and never shared. The non-commercial licence means a commercial system would need its own photos. Errors are uneven: Paper is over-predicted and Miscellaneous Trash missed most. The model should be a second opinion with a person deciding: photos under 70% confidence go for checking, and staff corrections are kept for retraining.
