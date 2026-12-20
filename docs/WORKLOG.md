# Work log

IT8414 Group 3, Landfill Waste Sorting with Deep Learning.

Our weekly log book, one row per week and one column per member, from the week the data work started. It is the same log as report Appendix B. The repository's full commit history is the second record of who did what.

Members: Ali Haji (202201868), Mohamed Alradhi (202203673), Sayed Fadhul Hashem (202301830).

Commit history: https://github.com/SayedFadhul/IT8414_Group_Project/commits/main

## Week 8 (8 to 12 Nov)

- Ali Haji: Loads the libraries, sets the seed, data paths and 9 class names, downloads the dataset and lists every photo with its class.
- Mohamed Alradhi: Exploratory data analysis: Figure 1: images per class. Figure 2: privacy check. Figure 3: photos of the same item taken twice (near-duplicate).
- Sayed Fadhul Hashem: Splits the photos 60/20/20 into training, validation and test, keeping near-duplicate pairs together.

## Week 9 (15 to 19 Nov)

- Ali Haji: Added TensorFlow and Keras to the setup and set the image size to 224 × 224 and the batch size to 32.
- Mohamed Alradhi: Wrote the learning-curve plot, which shows the loss and accuracy for each epoch and marks the best epoch.
- Sayed Fadhul Hashem: Loaded the training and validation photos at 224 × 224 and wrote the training function, which scores each model on the validation set (accuracy and macro-F1).

## Week 10 (22 to 26 Nov)

- Ali Haji: Built the baseline CNN with four Conv2D and MaxPooling blocks, then Flatten and Dense layers, and checked its 1,421,129 parameters.
- Mohamed Alradhi: Used the learning curves to show that the baseline CNN overfits, then built a regularised CNN with augmentation, dropout and early stopping to fix it.
- Sayed Fadhul Hashem: Trained both CNNs and compared them on the validation set. The regularised CNN did better than the baseline.

## Week 11 (29 Nov to 3 Dec)

- Ali Haji: Started the MobileNetV2 model with ImageNet weights and a frozen base (still in progress).
- Mohamed Alradhi: Started the new head for MobileNetV2: GlobalAveragePooling, Dropout and a Dense layer for the 9 classes (still in progress).
- Sayed Fadhul Hashem: Started fine-tuning the later layers of MobileNetV2 with a small learning rate (still in progress).

## Week 12 (6 to 10 Dec)

- Ali Haji: Added Figure 4 (one photo per class), tuned the learning rate and batch size of the baseline CNN and wrote the error analysis.
- Mohamed Alradhi: Added Figure 5 (background brightness), tuned the dropout rate and augmentation strength, and wrote Grad-CAM and the prediction on any photo.
- Sayed Fadhul Hashem: Finished the two-step MobileNetV2 training, tuned class weights and fine-tune depth, chose the final model, saved the models and wrote the test-set evaluation.

## Week 13 (13 to 19 Dec)

- Ali Haji: Wrote the conclusion cell and report sections 2.1, 2.4, 4.3, 5.5, 6.1, 6.2, 6.5 and 7.
- Mohamed Alradhi: Wrote report sections 2.3, 4.2, 4.4, 4.5, 5.1, 5.2, 6.3 and 6.4.
- Sayed Fadhul Hashem: Ran the final notebook on Colab, wrote the abstract and report sections 1, 3, 4.1, 4.6, 5.3 and 5.4, and put the report and slides together.
