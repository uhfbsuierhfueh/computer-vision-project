# Computer Vision Capstone & Portfolio Notebooks

Ten self-contained **Google Colab notebooks** for the *CSE381 / CSE5635 Computer Vision* capstone and portfolio catalog (MSA University, Faculty of Engineering). Each notebook is a small experiment bench: you pick the algorithm, change the hyper-parameters with sliders and dropdowns, and the notebook logs every run into one comparison table with charts, so you can **see how each choice changes the result**.

> **Replace `YOUR_USERNAME/YOUR_REPO`** in the Colab badges below with your own GitHub path after you push this repository.

---

## Contents

| Tier | # | Project | Notebook | Open in Colab |
|---|---|---|---|---|
| 1 | 1 | Automatic Document & ID Scanner | [`Project01_Document_and_ID_Scanner.ipynb`](notebooks/tier1_foundational/Project01_Document_and_ID_Scanner.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier1_foundational/Project01_Document_and_ID_Scanner.ipynb) |
| 1 | 3 | Landmark & Campus Panorama Stitcher | [`Project03_Panorama_Stitcher.ipynb`](notebooks/tier1_foundational/Project03_Panorama_Stitcher.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier1_foundational/Project03_Panorama_Stitcher.ipynb) |
| 1 | 4 | Egyptian Currency Coin Counter & Sorter | [`Project04_Egyptian_Coin_Counter.ipynb`](notebooks/tier1_foundational/Project04_Egyptian_Coin_Counter.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier1_foundational/Project04_Egyptian_Coin_Counter.ipynb) |
| 1 | 5 | Automated Bubble-Sheet Exam Grader | [`Project05_Bubble_Sheet_Exam_Grader.ipynb`](notebooks/tier1_foundational/Project05_Bubble_Sheet_Exam_Grader.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier1_foundational/Project05_Bubble_Sheet_Exam_Grader.ipynb) |
| 2 | 8 | Photogrammetric Fruit & Produce Sizer | [`Project08_Fruit_and_Produce_Sizer.ipynb`](notebooks/tier2_intermediate/Project08_Fruit_and_Produce_Sizer.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier2_intermediate/Project08_Fruit_and_Produce_Sizer.ipynb) |
| 2 | 10 | Multi-Exposure HDR Fusion | [`Project10_HDR_Fusion_Playground.ipynb`](notebooks/tier2_intermediate/Project10_HDR_Fusion_Playground.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier2_intermediate/Project10_HDR_Fusion_Playground.ipynb) |
| 2 | 11 | Build-Your-Own ISP | [`Project11_Build_Your_Own_ISP.ipynb`](notebooks/tier2_intermediate/Project11_Build_Your_Own_ISP.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier2_intermediate/Project11_Build_Your_Own_ISP.ipynb) |
| 3 | 13 | Egyptian Crop Leaf-Disease Classifier | [`Project13_Crop_Leaf_Disease_Classifier.ipynb`](notebooks/tier3_advanced/Project13_Crop_Leaf_Disease_Classifier.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier3_advanced/Project13_Crop_Leaf_Disease_Classifier.ipynb) |
| 3 | 14 | Arabic Handwritten Character Classifier | [`Project14_Arabic_Character_Classifier.ipynb`](notebooks/tier3_advanced/Project14_Arabic_Character_Classifier.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier3_advanced/Project14_Arabic_Character_Classifier.ipynb) |
| 3 | 18 | Medical Imaging Screening Classifier | [`Project18_Medical_Imaging_Screening_Classifier.ipynb`](notebooks/tier3_advanced/Project18_Medical_Imaging_Screening_Classifier.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/tier3_advanced/Project18_Medical_Imaging_Screening_Classifier.ipynb) |

The numbers (1, 3, 4, ...) are the project numbers from the course's *Capstone & Portfolio Project Catalog*.

---

## Quick start

1. Open a notebook with its **Open in Colab** badge (or upload the `.ipynb` file to <https://colab.research.google.com>).
2. **Tier 3 notebooks only:** switch to a GPU with `Runtime → Change runtime type → T4 GPU`. Tier 1 and 2 notebooks run fine on the default CPU runtime.
3. Run the cells **from top to bottom once**.
4. Change the settings in the **🎛️ Playground** cell (a Colab form: dropdowns and sliders) and re-run it, or run the ready-made **Experiment A–F** cells.
5. Read the comparison table and charts near the end of the notebook, then answer the **report questions** in the last cell.

No local installation is needed. Everything installs itself inside Colab.

---

## What every notebook contains

All ten notebooks follow the same layout, so once you know one you know them all.

| Section | What it does |
|---|---|
| **Intro** | The problem, the pipeline, and a table of everything you can change |
| **Setup & data** | Imports, plus data that is either *generated* (Tiers 1–2) or *downloaded* (Tier 3) |
| **Engine** | The implementation. Run once; you do not need to edit it |
| **🎛️ Playground** | A form of sliders and dropdowns that defines the current configuration |
| **First run** | Runs your playground configuration and shows the result |
| **Experiments A–F** | Ready-made sweeps (one hyper-parameter or one algorithm at a time) plus a "your own experiment" cell |
| **Compare everything** | One sortable table of every run, and bar charts or curves |
| **Your own data (optional)** | Upload your own photos and run the same pipeline |
| **Report questions** | Questions to answer when writing up your results |

**Every run is logged automatically.** Experiments are comparable because the data and random seeds are fixed.

---

## The projects

### Tier 1: Foundational (classical computer vision)

These notebooks **generate their own test data** (synthetic scenes with known ground truth), so every setting is scored with a real number, and no photos are needed.

**Project 1: Document & ID Scanner.** Turn a tilted photo of a page or ID card into a flat, clean scan.
Compare corner finders (Canny + contours, threshold + contours, Hough-line intersection), Canny/blur/approximation parameters, and clean-up methods (adaptive Gaussian/mean, Otsu, Sauvola, shadow removal). Scored by corner error, success rate, SSIM and ink F1. Can export a multi-page PDF (optionally searchable with Tesseract).

**Project 3: Panorama Stitcher.** Stitch several overlapping photos into one wide image.
Compare SIFT / ORB / AKAZE, the ratio test, RANSAC variants and thresholds, and blending (none, average, feather, multi-band) with exposure compensation. Includes shuffled-photo **automatic ordering** and OpenCV's built-in `Stitcher` as a baseline. Scored by alignment error, inliers and PSNR against the ideal panorama.

**Project 4: Egyptian Coin Counter & Sorter.** Count coins in a photo, classify them by size, and total their value.
Compare Hough, Hough-ALT and watershed detectors, blur and Hough parameters, calibration with a reference disc vs a fixed scale, and size-only vs size + colour classification. Scored by exact-total rate, denomination accuracy and value error. *Coin diameters are demo values; edit `DENOMS` to match your real coins.*

**Project 5: Bubble-Sheet Exam Grader.** Grade multiple-choice sheets from a photo, and **flag** ambiguous marks instead of silently mis-grading.
Compare binarisation methods, template-grid vs contour bubble location, fill thresholds, absolute vs relative decision rules, and review flags on vs off. Includes item analysis (facility per question) and a **printable blank template** you can fill in and photograph. Scored by mark accuracy, silent-error rate and score error.

### Tier 2: Intermediate (calibration, ISP, geometry)

Also fully synthetic: no photos needed.

**Project 8: Fruit & Produce Sizer.** Measure real-world fruit size in millimetres from one photo using a credit-card-sized reference object.
Compare Otsu / adaptive / k-means / GrabCut segmentation, colour channels, morphology, pixels-per-mm, and rectangle vs ellipse measurement; includes size grading and ripeness from colour. Scored by length/width/area error in **mm**, recall and false positives.

**Project 10: HDR Fusion.** Merge an exposure bracket to recover detail in both bright and dark regions.
Compare single exposure, Mertens, Debevec, Robertson and your own weighted merge; Reinhard / Drago / Mantiuk tone-mapping; number and spacing of exposures; noise and camera shake (alignment and ghost rejection). Scored by shadow detail, highlight detail, clipping and radiance accuracy.

**Project 11: Build-Your-Own ISP.** Turn a simulated RAW Bayer mosaic into a finished image: black level → demosaic → white balance → gamma → denoise → sharpen.
Compare demosaicing (nearest, bilinear and Malvar-He-Cutler written from scratch, OpenCV's), white-balance methods (including before vs after demosaic), gamma curves, denoisers and ISO. Includes an interactive stage-by-stage widget and an optional cell for your own `.dng` RAW file. Scored by PSNR, SSIM and colour error (ΔE).

### Tier 3: Advanced (transfer learning with PyTorch)

These notebooks use real datasets and a **classical baseline vs transfer-learned CNN** comparison. A GPU is strongly recommended.

**Project 13: Crop Leaf-Disease Classifier.** Classify leaf diseases (tomato, potato, pepper) from PlantVillage. Classical baseline: HSV colour histogram + LBP texture → kNN/SVM/random forest.

**Project 14: Arabic Handwritten Character Classifier.** Classify the 28 Arabic letters from the AHCD dataset. Classical baseline: HOG → kNN/SVM. Horizontal flips are disabled because they would corrupt the letters.

**Project 18: Medical Imaging Screening Classifier.** Classify medical images using MedMNIST (pneumonia chest X-ray, retinopathy grades, or breast ultrasound). Uses class-weighted loss for imbalance, per-class precision/recall and an **occlusion-map** explanation. *Educational project only; not a diagnostic tool.*

**Playground options common to all three:** architecture (ResNet18/50, MobileNetV3, EfficientNet-B0, DenseNet121, ConvNeXt-Tiny), pretrained vs scratch, frozen backbone vs full fine-tuning, learning rate, optimizer, scheduler, batch size, image size, dropout, weight decay, label smoothing, augmentation, and class weights. Results include confusion matrices, classification reports and misclassified examples. Select models by **validation** accuracy and use the test set only for your final write-up.

---

## Data sources

| Notebook | Data | How it is obtained |
|---|---|---|
| Tier 1 (1, 3, 4, 5) | Synthetic scenes with known ground truth | Generated in the notebook (uses a few sample images bundled with `scikit-image`) |
| Tier 2 (8, 10, 11) | Synthetic scenes / simulated sensor | Generated in the notebook |
| 13 | [PlantVillage](https://www.kaggle.com/datasets/emmarex/plantdisease) | Downloaded with `kagglehub` |
| 14 | [AHCD](https://www.kaggle.com/datasets/mloey1/ahcd1) | Downloaded with `kagglehub` |
| 18 | [MedMNIST v2](https://medmnist.com/) | Installed with `pip install medmnist` |

Every notebook also has an optional cell for running its pipeline on **your own photos**.

---

## Suggested repository layout

```
.
├── README.md
└── notebooks/
    ├── tier1_foundational/
    │   ├── Project01_Document_and_ID_Scanner.ipynb
    │   ├── Project03_Panorama_Stitcher.ipynb
    │   ├── Project04_Egyptian_Coin_Counter.ipynb
    │   └── Project05_Bubble_Sheet_Exam_Grader.ipynb
    ├── tier2_intermediate/
    │   ├── Project08_Fruit_and_Produce_Sizer.ipynb
    │   ├── Project10_HDR_Fusion_Playground.ipynb
    │   └── Project11_Build_Your_Own_ISP.ipynb
    └── tier3_advanced/
        ├── Project13_Crop_Leaf_Disease_Classifier.ipynb
        ├── Project14_Arabic_Character_Classifier.ipynb
        └── Project18_Medical_Imaging_Screening_Classifier.ipynb
```

---

## Testing status and known caveats

- **Tier 1 and Tier 2 notebooks** were executed end to end on CPU in a test environment (OpenCV 5.0). Every cell ran except the optional file-upload cells and the interactive widgets, which could only be checked up to the point of creating the widgets.
- **Tier 3 notebooks** were checked for syntax and undefined names but **not trained**, because that needs a GPU and dataset downloads. Expect that a data-loading cell may need a small fix on first run:
  - *Kaggle downloads* (`kagglehub`) can fail without authentication. If so, upload the dataset to Colab manually and set `CUSTOM_ROOT` (Project 13) or the `path` variable (Project 14).
  - *AHCD orientation:* if the letters in the preview look mirrored or rotated, flip `FIX_ORIENTATION`, and check the letter names against a few samples.
- **OpenCV versions:** Colab's OpenCV may differ from the version used for testing. AKAZE exists in OpenCV 4.x but not in 5.0; the panorama notebook skips it when it is missing.
- **Defaults are tuned on synthetic data.** Several default parameters (for example the Hough thresholds and the coin radius correction) were chosen on the generated scenes. On real photos you will likely need different values, which is part of the exercise.
- **The synthetic documents contain English text** (OpenCV's built-in fonts). Test Arabic documents with your own photos.

---

## Tips for using these in a course or portfolio

- **Change one thing at a time**, and give every run a meaningful name; names appear in every table and plot.
- **Predict before you run.** Write down what you expect a parameter to do, then compare it with the numbers *and* with the images. Metrics can mislead (for example, the HDR "detail" score also rewards amplified noise), so always look at the output.
- **Select on validation, report on test.** In Tier 3, do not tune on the test set.
- **Export the evidence.** The comparison tables can be saved to CSV and the figures to PNG for a report or a LinkedIn post.
- **Answer the report questions** at the end of each notebook. They are designed to turn a pile of experiment runs into an explanation.

---

## Requirements

Colab already provides everything needed (Python 3, NumPy, pandas, Matplotlib, OpenCV, scikit-image, SciPy, PyTorch/torchvision, scikit-learn). Extra packages are installed by the notebooks themselves (`kagglehub` for Projects 13–14, `medmnist` for Project 18, and optionally `rawpy` or `pytesseract` for the optional upload cells).

To run locally instead, use Python 3.10+ with Jupyter and:

```
numpy pandas matplotlib opencv-python scikit-image scipy scikit-learn ipywidgets
torch torchvision kagglehub medmnist      # Tier 3 only
```

(`#@param` form fields are a Colab feature; locally they are ordinary Python assignments that you can edit directly.)

---

## Course information

Developed for **CSE381 / CSE5635 Computer Vision**, MSA University, Faculty of Engineering. Project definitions come from the course's *Capstone & Portfolio Project Catalog*.

## License

Choose a license for your repository (for example MIT) and add a `LICENSE` file. The datasets keep their own licenses; check the terms of PlantVillage, AHCD and MedMNIST before redistributing any data.
