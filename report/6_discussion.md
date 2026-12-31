# 6 Discussion

<!-- 6.1, 6.2 and 6.5: Ali Haji. 6.3 and 6.4: Mohamed Alradhi. -->

## 6.1 Interpretation of results against the objectives

All four objectives were achieved. We found no leakage in the split, six hyperparameters were optimised for three models and test performance was similar to validation performance. Grad-CAM and an error analysis can indicate where and why the model does not perform well.

## 6.2 Model comparison and deployment recommendation

Transfer learning contributed most to model performance. All MobileNetV2 models achieved around 0.80 (validation) and the best CNN achieved 0.608. The CNN must learn features (edges and textures) from 2,851 images whilst MobileNetV2 learnt these from ImageNet. Regularisation increased the test macro-F1 of the CNN from 0.520 to 0.616 and optimising hyperparameters contributed up to 0.056 (validation).

We would deploy the final model as it has the best test macro-F1, a recall of ≥0.646 for all classes and only 2.3 million parameters. However, its lead over the first MobileNetV2 model is within the range expected by chance, so either could be used.

## 6.3 Interpretability findings

Grad-CAM [@selvaraju2017] displays (as a ‘heat-map’) which regions of an image were used by a model to make a prediction, based on the gradients of the predicted class. In [[fig:gradcam]], the final model analysed both a can and cardboard box. For black plastic and a pen/cloth strip, most of the heat-map is on the floor adjacent to these items. Although the heat-maps are quite coarse, it appears that the floor can affect the model’s predictions, the risk highlighted in [[fig:background]].

![Grad-CAM on six test photos: each photo with its true class (top), then the prediction and heatmap of the baseline CNN (middle) and the final model (bottom). Red areas raised the predicted class's score most (notebook 9.1).](figures/fig_gradcam.jpg){#fig:gradcam width=6.3}

## 6.4 Limitations

All images come from one Australian landfill and have the same floor type. Therefore, the results may not apply to Bahrain where lighting, background and packaging differ. Each image relates to one type of waste but actual waste loads contain a mixture. Our duplicate check may not detect items re-photographed from a very different viewpoint. We used a single data split and trained each configuration once, changing one setting at a time. Consequently, small differences in [[tab:tuning]] may not be reliable and there may be a more suitable combination. The same final model was selected in a second complete run (with a validation macro-F1 of 0.811) but the regularised CNN decreased from 0.608 to 0.548. All other results are from the submitted notebook.

## 6.5 Ethical, privacy and bias considerations

Letters and envelopes fall under the Paper category. However, nothing was legible in our check. A better camera could obtain names and addresses and so images should only be retained for as long as required and should never be shared. As the licence is non-commercial, a commercial system would require its own images. The errors are not spread evenly either: Paper was over-predicted and Miscellaneous Trash was most missed. Consequently, the model should only provide a second ‘opinion’ on waste and a person should make the final decisions. Photos with low confidence (for example <70%) can be sent to staff and their amendments can then be used to re-train the model.
