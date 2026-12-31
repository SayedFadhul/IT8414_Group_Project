# 1 Introduction

<!-- Section 1: Sayed Fadhul Hashem. -->

## 1.1 Problem statement and motivation

Recyclable waste at landfills is typically buried and then lost. We have developed an image-based system to recognise the type of waste from a picture, to assist staff at landfill sites. Real waste is often dirty, crushed and mixed together. A model trained on pictures of clean products achieved just 49.69% accuracy for real waste whilst a model trained on real waste achieved 89.19% [@single2023]. Therefore, we utilise ‘RealWaste’ (photographed at a landfill site).

## 1.2 Aim and objectives

We aim to develop and assess deep learning models to categorise images of landfill waste into 9 materials. Our objectives are:

1. To produce a stratified 60/20/20 division of the data (grouping near-identical images together).
2. To train a baseline and regularised CNN and a MobileNetV2 ‘transfer’ model and optimise 6 hyperparameters using the validation data.
3. To assess the models once on the test data (using macro-F1, per-class results, confusion matrices, ROC-AUC and PR-AUC) and suggest one model for implementation.
4. To use Grad-CAM to analyse the final model’s predictions and investigate its errors.

## 1.3 Scope and assumptions

Only one item/pile per image is analysed. Multiple items and real-time use are therefore outside our scope. We assume that the labelled data are correct and that waste in Bahrain is sufficiently similar for our model to be applicable, however, Section 6.4 addresses this point.

## 1.4 Report structure

Sections 2-7 describe the background, data, methodology, results, discussion and conclusion. The appendices contain a ‘Statement of contribution’ ([[tab:contrib]]), a ‘Work log’ ([[tab:worklog]]) and a list of adapted resources ([[tab:sources]]).
