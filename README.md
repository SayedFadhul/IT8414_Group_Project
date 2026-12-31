# Landfill Waste Sorting with Deep Learning

IT8414 Deep Learning for Data Analytics, Group 3

- Ali Haji (202201868)
- Mohamed Alradhi (202203673)
- Sayed Fadhul Hashem (202301830)

Tutor: Dr. Shomona Jacob

GitHub: https://github.com/SayedFadhul/IT8414_Group_Project

We sort photos of landfill waste into nine materials using the RealWaste dataset. We compare a CNN trained from scratch, the same CNN with regularisation, and MobileNetV2 transfer learning. The final model, MobileNetV2 fine-tuned from layer 70, reaches 0.823 accuracy and 0.824 macro-F1 on the test set.

## Files

| File | What it is |
|---|---|
| IT8414_G3_Report.pdf | The report, with the cover sheet and the signed contribution statement |
| IT8414_G3_Notebook.ipynb | The notebook, with all outputs |
| IT8414_G3_Notebook.pdf | The same notebook as a PDF |
| IT8414_G3_Slides.pptx | The presentation slides |
| IT8414_G3_WorkLog.pdf | Our weekly work log |
| DATA.md | The dataset link, licence and preparation script |

On GitHub the notebook is in `notebooks/`, the report in `report/`, the slides in `slides/`, and DATA.md and the work log in `docs/`. The dataset and the trained models are not included: the notebook downloads the data and trains the models itself.

## Environment

Our results come from Google Colab with a T4 GPU:

| Library | Version |
|---|---|
| Python | 3.13.18 |
| TensorFlow | 2.22.0 |
| Keras | 3.15.1 |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.9.1 |
| Pillow | 13.0.0 |

scikit-learn must be 1.9.1, because another version can give a different split. Section 1.0 of the notebook prints the versions.

## How to run it

On Google Colab:

1. Open the notebook: https://colab.research.google.com/github/SayedFadhul/IT8414_Group_Project/blob/main/notebooks/IT8414_G3_Notebook.ipynb
2. Choose Runtime > Change runtime type > T4 GPU.
3. Choose Runtime > Run all.

The first cell installs scikit-learn 1.9.1 and section 2.0 downloads the dataset. A full run takes about 35 minutes and saves the models to `models/`.

On a PC, we tested the notebook with Python 3.12 and TensorFlow 2.21.0 on the CPU. Install the libraries with:

    pip install tensorflow==2.21.0 numpy pandas matplotlib pillow scikit-learn==1.9.1 ipykernel

Then open the notebook in VS Code or Jupyter and choose Run All. Each training epoch takes about a minute on a CPU.

## Expected results

Section 4.0 prints the test-set fingerprint `e9c3df307b09`. Section 8.0 gives the test results:

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Baseline CNN | 0.521 | 0.520 |
| Regularised CNN | 0.629 | 0.616 |
| MobileNetV2 fine-tuned from layer 100 | 0.820 | 0.823 |
| MobileNetV2 fine-tuned from layer 70 (final) | 0.823 | 0.824 |

GPU training is not exactly the same every time, so a new run gives slightly different scores. In our second run, the test macro-F1 of the two MobileNetV2 models moved by less than 0.01, and that of the two CNNs by up to 0.06.

## Demo: try a new photo

Run the notebook first. Then, in section 9.3, change the `PHOTO` line to the path of any photo and run that cell. It shows the predicted class, the confidence and a Grad-CAM heatmap.
