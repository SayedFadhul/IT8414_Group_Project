# Landfill Waste Sorting with Deep Learning

IT8414 Deep Learning for Data Analytics, Bahrain Polytechnic, Semester 1 2026-2027
Group 3: Sayed Fadhul Hashem (202301830, leader), Ali Haji (202201868), Mohamed Alradhi (202203673)
Tutor: Dr. Shomona Jacob
GitHub: https://github.com/SayedFadhul/IT8414_Group_Project

We sort photos of landfill waste into nine materials (cardboard, food organics, glass, metal, miscellaneous trash, paper, plastic, textile trash and vegetation) using the RealWaste dataset. We compare a CNN trained from scratch, the same CNN with regularisation, and MobileNetV2 transfer learning. The final model, MobileNetV2 fine-tuned from layer 70, gets 0.823 accuracy and 0.824 macro-F1 on the held-out test set. Always guessing the biggest class would get 0.195.


## 1. Files

- IT8414_Group03_WasteSorting_Report.pdf: the report.
- IT8414_Group03_WasteSorting.ipynb: the notebook, sections 1.0 to 10.0, with all outputs saved.
- IT8414_Group03_WasteSorting_Notebook.pdf: a PDF export of the same notebook, for reading without Jupyter.
- IT8414_Group03_WasteSorting_Slides.pptx: the presentation slides, with speaker notes.
- DATA.md: the dataset link, licence and preparation steps.
- IT8414_Group03_WasteSorting_WorkLog.pdf: our weekly work log. The commit history is on GitHub: https://github.com/SayedFadhul/IT8414_Group_Project/commits/main
- README.md: this file.

On GitHub the same files sit in folders: notebooks/ (notebook and PDF export), report/, slides/ and docs/ (DATA.md, work log, sources).

The dataset (656.6 MB) and the trained models are not included. The notebook downloads the data and trains and saves the models itself.


## 2. Environment

Our final results come from Google Colab with a T4 GPU:

    Python 3.13.18
    TensorFlow 2.22.0
    Keras 3.15.1
    NumPy 2.4.6
    pandas 2.2.3
    scikit-learn 1.9.1
    Pillow 13.0.0

On a Windows PC we use Python 3.12.10 with TensorFlow 2.21.0, Keras 3.13.2, NumPy 2.5.4, pandas 3.1.0, matplotlib 3.11.2, Pillow 13.0.0 and scikit-learn 1.9.1. TensorFlow on Windows runs on the CPU only.

scikit-learn must be 1.9.1 on both, because another version can give a different split. Section 1.0 prints the versions and the device, so you can compare them with the list above.


## 3. How to reproduce the results

Option A: Google Colab (what we used)

1. Open the notebook in Colab: https://colab.research.google.com/github/SayedFadhul/IT8414_Group_Project/blob/main/notebooks/IT8414_Group03_WasteSorting.ipynb
2. Choose Runtime > Change runtime type > T4 GPU.
3. Choose Runtime > Run all.

The first cell installs scikit-learn 1.9.1. Section 2.0 downloads the dataset and checks it. The whole run takes about 35 minutes on a T4 and saves the three models to models/.

Option B: a PC

1. Install Python 3.12.
2. In the folder with the notebook, run:

       python -m venv .venv
       .venv\Scripts\activate
       pip install tensorflow==2.21.0 keras==3.13.2 numpy==2.5.4 pandas==3.1.0 matplotlib==3.11.2 pillow==13.0.0 scikit-learn==1.9.1 ipykernel

3. Open the notebook in VS Code or Jupyter, pick the .venv kernel and choose Run All.

On a PC the notebook keeps the data in a data folder one level above the notebook's folder (../data). Without internet, put realwaste.zip there first (see DATA.md). On a CPU the run is much slower, about a minute per training epoch.


## 4. What you should see

- Section 4.0 prints the test-set fingerprint e9c3df307b09. Any other value means a different split.
- Section 8.0 gives the test results:

      Model                           Accuracy   Macro-F1
      Baseline CNN                     0.521      0.520
      Regularised CNN                  0.629      0.616
      MobileNetV2 fine-tuned           0.820      0.823
      MobileNetV2 from layer 70        0.823      0.824   (final model)

The seed fixes the split and the starting weights, but training on a GPU is not exactly the same every time, so a new run can move the scores a little.


## 5. Trying the model on a new photo

Section 9.3 loads the saved final model and classifies one photo, with a Grad-CAM heatmap. Change the PHOTO line to the path of any photo and run the cell again. No training is needed, as long as models/final_model.keras exists from a full run.


## 6. Notebook sections

1.0 Setup, 2.0 Data loading, 3.0 Exploratory data analysis, 4.0 Preprocessing and splitting, 5.0 Baseline model, 6.0 Improved model (MobileNetV2), 7.0 Hyperparameter experiments, 8.0 Test-set evaluation, 9.0 Interpretability and error analysis, 10.0 Conclusion.

Every code cell starts with the name of the member who wrote it. The sources we adapted, and what we changed, are listed in Appendix C of the report.
