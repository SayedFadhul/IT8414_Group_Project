# 1 Introduction

<!-- Section 1: Sayed Fadhul Hashem. -->

## 1.1 Problem statement and motivation

Recyclable material that reaches a landfill is usually buried and lost. We build an image classifier that names the material of a waste item from a photo, to help landfill reception staff. Real waste is dirty, crushed and mixed. A model trained on clean product photos scored only 49.69% on it, while one trained on real waste scored 89.19% [@single2023]. This is why we use RealWaste, which was photographed at a landfill.

## 1.2 Aim and objectives

Our aim is to build and evaluate deep learning models that sort photos of landfill waste into nine material classes. The objectives are to:

1. make a stratified 60/20/20 split that keeps near-duplicate photos together
2. train a baseline CNN, a regularised CNN and a MobileNetV2 transfer model, and tune six hyperparameters on the validation set
3. test the models once on the test set with macro-F1, per-class metrics, confusion matrices, ROC-AUC and PR-AUC, and choose one to deploy
4. explain the final model's decisions with Grad-CAM and study its errors.

## 1.3 Scope and assumptions

Each photo shows one item or pile with one label, so photos with several items and real-time use are out of scope. We assume the labels are correct and that the waste in RealWaste looks like the waste in Bahrain. Section 6.4 discusses this.

## 1.4 Report structure

Section 2 gives the background, Section 3 the data, Section 4 the method, Section 5 the results, Section 6 the discussion and Section 7 the conclusion. The appendices hold the contribution statement ([[tab:contrib]]), the work log ([[tab:worklog]]) and the sources we adapted ([[tab:sources]]).
