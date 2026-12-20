# DATA: RealWaste dataset

IT8414 Group 3, Landfill Waste Sorting with Deep Learning.

The dataset is 656.6 MB, so it is not included in the submission. The notebook downloads it by itself on the first run. This file gives the link, the licence and the preparation steps.


## 1. Source

- Name: RealWaste
- Link: https://archive.ics.uci.edu/dataset/908/realwaste
- Publisher: UCI Machine Learning Repository, doi: 10.24432/C5SS4G
- Authors: S. Single, S. Iranmanesh and R. Raad
- Where the photos come from: the reception point of the Whyte's Gully landfill in Wollongong, Australia
- File: realwaste.zip, 688,545,323 bytes
- SHA-256 of the zip: 1EDE08B32358EE62065BCC1C8CB47A2ECE04E8DFF5B1FB53342BB8750895B2F3

Cite it as:

[1] S. Single, S. Iranmanesh, and R. Raad, "RealWaste: A novel real-life data set for landfill waste classification using deep learning," Information, vol. 14, no. 12, p. 633, 2023.


## 2. Licence

The authors' README inside the zip gives CC BY-NC-SA 4.0. The UCI page shows CC BY 4.0. We follow the stricter one, CC BY-NC-SA 4.0. Our use is non-commercial and for study, we credit the authors, and we do not share the photos themselves.


## 3. What is in it

4,752 colour photos (JPEG, 524 x 524 pixels), one folder per class:

    Plastic               921
    Metal                 790
    Paper                 500
    Miscellaneous Trash   495
    Cardboard             461
    Vegetation            436
    Glass                 420
    Food Organics         411
    Textile Trash         318
    Total               4,752

The largest class is 2.9 times the smallest. Always guessing Plastic would be right 19.4% of the time, so any model has to beat that.


## 4. Preparation script

The preparation script is the first part of the notebook (IT8414_Group03_WasteSorting.ipynb). Run sections 1.0 to 4.0 in order. Nothing has to be downloaded by hand.

1. Section 1.0 sets the paths. On Colab the zip goes to data/realwaste.zip. On a PC it goes to ../data/realwaste.zip, a data folder one level above the notebook's folder.
2. Section 2.0 downloads the zip if it is missing, stops if its SHA-256 does not match the value above, unzips it, makes a table with one row per photo, recounts the classes against the published counts and opens every photo to check that none is broken.
3. Section 3.0 finds near-duplicate photos (the same item photographed twice) with a 256-bit image fingerprint.
4. Section 4.0 splits the photos and loads the training and validation photos at 224 x 224 pixels.

The download step in section 2.0 is:

    urllib.request.urlretrieve(DATA_URL, ZIP_PATH)
    with open(ZIP_PATH, "rb") as f:
        digest = hashlib.sha256(f.read()).hexdigest()
    assert digest == ZIP_SHA256, "Wrong or broken zip: delete it and run again"
    shutil.unpack_archive(ZIP_PATH, DATA_DIR)

where DATA_URL is https://archive.ics.uci.edu/static/public/908/realwaste.zip.

To work without internet (for example on the demo computer), put realwaste.zip in the data folder first. Section 2.0 then skips the download and only checks and unzips it.


## 5. Split

The split is 60% training, 20% validation and 20% test, with seed 42:

    Training     2,851 photos
    Validation     950 photos
    Test           951 photos

- It is stratified, so every class has the same share in each set (within 0.1 percentage points).
- It is grouped, so the two near-duplicate pairs (Food Organics_81 and _82, Metal_216 and _217) each stay in one set, and the test set has no copy of a training photo.
- It uses scikit-learn 1.9.1 (StratifiedGroupKFold). Another version can give a different split.
- The notebook prints a test-set fingerprint. It must be e9c3df307b09. Any other value means a different split.
- The test photos are loaded only in section 8.0, once, after all tuning is done.


## 6. Checks we ran

- All 4,752 photos open without errors, and all are 524 x 524 RGB (section 2.0).
- The class counts match the published counts exactly (section 2.0).
- No two photos are identical. The closest pair differs in 10 of 256 fingerprint bits (section 3.0).
- Every photo shows one item or pile on the same light concrete floor. The median brightness of the photo edges is 160 to 184 out of 255 in every class (section 3.0, Figure 5).
- The Paper class includes envelopes and letters, but no name or address can be read at 524 x 524 (section 3.0, Figure 2).
