# 2 Background and related work

<!-- 2.1 and 2.4: Ali Haji. 2.2: all three members. 2.3: Mohamed Alradhi. -->

## 2.1 Application domain overview

Landfills still identify waste mostly by visual inspection, weighing and manual sorting, which are subjective, labour-heavy and hard to scale [@single2023]. A classifier where trucks unload could give staff a quick second opinion.

## 2.2 Review of related approaches

The four RealWaste studies in [[tab:published]] all fine-tune ImageNet models and report the same hard classes: Miscellaneous Trash scored lowest for Single et al. [@single2023], and every model in [@younis2024] confused metal with plastic.

Table: Published results on RealWaste {#tab:published}

| Study | Best model | Protocol | Result |
|---|---|---|---|
| Single et al., 2023 [@single2023] | Inception V3 (MobileNetV2: 88.15%) | 80/20 training and validation, separate test set | 89.19% test accuracy |
| Younis and Obaid, 2024 [@younis2024] | EfficientNet | 50/20/30 split | 96.31% test accuracy |
| Kumar et al., 2026 [@kumar2026] | ResNet101 | 70/15/15 split | 98.86% validation accuracy |
| Qohhar et al., 2026 [@qohhar2026] | EfficientNet-B4 | Exact and near-duplicate check (MD5, pHash) | 93.26% accuracy, macro-F1 0.938 |

The protocols differ, so the scores of 88% to 99% cannot be ranked directly. Kumar et al. report validation accuracy, the score that also guided their training [@kumar2026], only Qohhar et al. checked for duplicates, finding three near-duplicates [@qohhar2026], and most studies lead with accuracy, which can hide a weak small class.

These studies shaped our design: near-duplicates stay in one set, the test set is used once, macro-F1 is the main metric so small classes count, and Grad-CAM [@selvaraju2017] checks whether a model looks at the item or the floor. We chose MobileNetV2 [@sandler2018] because Single et al. found it only about one point behind their best model.

## 2.4 Justification of the chosen approach

With 2,851 training photos a CNN trained from scratch has little to learn from, so we compare it with transfer learning; a dense network on raw pixels would ignore where things are and need far more parameters. Larger pretrained models score higher on RealWaste, but MobileNetV2 has 3.5 million parameters (Inception V3 23.9 million, ResNet50 25.6 million) and is the fastest of the three on a CPU [@kerasapps], which suits a reception point with an ordinary computer.
