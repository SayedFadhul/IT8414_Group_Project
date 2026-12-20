# 4 Methodology

<!-- 4.1 and 4.6: Sayed Fadhul Hashem. 4.2, 4.4 and 4.5: Mohamed Alradhi. 4.3: Ali Haji. -->

## 4.1 Overall workflow

[[fig:workflow]] shows the workflow, which follows the notebook's sections. The test set is opened only once, at the end.

![Project workflow. The numbers in brackets are the notebook sections.](figures/fig_workflow.png){#fig:workflow width=6.3}

## 4.6 Evaluation metrics and justification

Macro-F1, the mean of the nine per-class F1 scores (F1 = 2PR/(P + R)), is our main metric: Textile Trash (6.6% of the test set) counts as much as Plastic (19.5%), so a weak small class cannot hide behind good accuracy [@sklearnmetrics]. [[tab:metrics]] gives the reason for each metric.

Table: Metrics and why we report them {#tab:metrics}

| Metric | Why it suits this problem |
|---|---|
| Macro precision, recall and F1 | Every class counts the same, whatever its size |
| Per-class precision and recall | The two errors cost different things: low recall for a recyclable class buries material, low precision contaminates a recycling stream |
| Accuracy with the majority baseline | Comparison with published work and with always predicting Plastic (19.5% of the test set) |
| ROC-AUC (each class against the rest) | How well the probabilities separate each class from the others, at any cut-off |
| PR-AUC (average precision) | More affected than ROC-AUC by mistakes on small classes |
| Confusion matrix | Which classes are mixed up, for the error analysis |
