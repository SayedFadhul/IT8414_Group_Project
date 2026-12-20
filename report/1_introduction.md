# 1 Introduction

<!-- Section 1: Sayed Fadhul Hashem. -->

## 1.1 Problem statement and motivation

Global municipal solid waste is expected to grow from 2.01 billion tonnes a year in 2016 to 3.40 billion by 2050 [@kaza2018]. Bahrain collected 1.477 million tonnes of municipal waste in 2025 [@gdn2026]. Its main landfill, at Askar, reached its end-use capacity in 2016 but still receives waste [@ebrahim2017], and a new engineered landfill is planned [@tribune2024]. Every recyclable item buried there is lost.

We build an image classifier that names the material of a waste item from a photo, as a decision aid for landfill reception and material-recovery staff. Real waste is dirty, crushed and mixed: a model trained on clean product photos scored 49.69% on real landfill waste, against 89.19% for one trained on real waste [@single2023]. We therefore use RealWaste, photographed at a landfill's reception point [@uci2023].

## 1.2 Aim and objectives

**Aim:** to build and critically evaluate deep learning models that classify photos of landfill waste into nine material classes.

1. Make a stratified 60/20/20 split with near-duplicate photos kept together, and show that nothing leaks between the sets.
2. Train a baseline CNN, a regularised CNN and a MobileNetV2 transfer model, and tune six hyperparameters on the validation set.
3. Evaluate the models once on the test set with macro-F1, per-class precision and recall, confusion matrices, ROC-AUC and PR-AUC against a majority-class baseline, and choose one to deploy.
4. Explain the final model's decisions with Grad-CAM and analyse its errors by class.

## 1.3 Scope and assumptions

Each photo shows one item or pile with one label; several items per scene and real-time use are out of scope. We assume the labels are correct and that RealWaste's items resemble the waste arriving in Bahrain, which Section 6.4 questions.

## 1.4 Report structure

Sections 2 to 4 cover the background, data and methods, Section 5 the results, Section 6 the discussion with limitations and ethics, and Section 7 the conclusion.
