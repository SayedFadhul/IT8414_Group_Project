# 6 Discussion

<!-- 6.1, 6.2 and 6.5: Ali Haji. 6.3 and 6.4: Mohamed Alradhi. -->

## 6.1 Interpretation of results against the objectives

All four objectives were met. The split has no leakage, six hyperparameters were tuned on three models, and the final model's test scores are close to its validation scores. Grad-CAM and the error analysis show where the model fails and suggest why.

## 6.2 Model comparison and deployment recommendation

Transfer learning made the biggest difference. Every MobileNetV2 run scored about 0.80 on validation, against 0.608 for the best CNN. The CNN has to learn edges and textures from only 2,851 photos, while MobileNetV2 starts with features already learned on ImageNet. Regularisation raised the CNN's test macro-F1 from 0.520 to 0.616, while tuning mattered less, with a largest gain of 0.056 on validation.

We would deploy the final model. It has the best test macro-F1, a recall of at least 0.646 in every class, and only 2.3 million parameters. Its lead over the first MobileNetV2 run is within the chance range, so either model would work.

## 6.3 Interpretability findings

Grad-CAM [@selvaraju2017] uses the gradients of the predicted class to show which parts of the photo the model used, as a heatmap. In [[fig:gradcam]] the final model looks at the can and the cardboard box. For the black plastic, the cloth strip and the pen, most of the heat is on the floor next to the item. The heatmaps are coarse, but this suggests the floor sometimes affects the prediction, which is the risk [[fig:background]] pointed to.

![Grad-CAM on six test photos: each photo with its true class (top), then the prediction and heatmap of the baseline CNN (middle) and the final model (bottom). Red areas raised the predicted class's score most (notebook 9.1).](figures/fig_gradcam.jpg){#fig:gradcam width=6.3}

## 6.4 Limitations

All photos come from one Australian landfill with one kind of floor, so the results may not hold in Bahrain, where the lighting, background and packaging are different. Each photo also shows one kind of waste, while real loads are mixed. Our duplicate check can miss an item photographed again from a very different angle. Finally, each setting was trained only once, so small differences in [[tab:tuning]] are not reliable. We ran the notebook a second time to check this. The same final model was chosen, with a validation macro-F1 of 0.811, but the regularised CNN fell from 0.608 to 0.548, below its run with weaker augmentation. This second run is separate: all our other results come from the submitted notebook.

## 6.5 Ethical, privacy and bias considerations

The Paper class contains envelopes and letters. Nothing was readable in our check, but a better camera could capture names and addresses, so photos should be kept only as long as needed and never shared. The licence is non-commercial, so a commercial system would need its own photos. The errors are also uneven, as Paper is over-predicted and Miscellaneous Trash is missed most. The model should therefore only give a second opinion, with a person making the final decision. Photos with a confidence under 70% can go to staff to check, and their corrections can be kept for retraining.
