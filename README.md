# Facial-Feature Classification of Exercise Phases

> **Computer vision project - STAPS / IEAP**
> Classifying facial images captured before, during, and after exercise, and exploring how selected facial features change over time.

## Project overview

This project investigates whether facial appearance and facial geometry can help distinguish three squat-exercise phases:

| Label | Meaning |
| --- | --- |
| `pre` | Before exercise |
| `per` | During exercise |
| `post` | After exercise |

The main workflow is implemented in [`project.ipynb`](project.ipynb). It detects a face, extracts colorimetric and geometric measurements, compares classification models, selects informative features, and evaluates a Random Forest classifier. A second analysis uses selected features to explore temporal patterns for two subjects.

This is an **offline research notebook**, not a deployable application: the repository does not currently provide a command-line prediction tool, web service, or real-time video interface. The findings are exploratory and are not intended for medical or clinical decisions.

## How the workflow works

### 1. Image preparation and face analysis

The notebook uses OpenCV's Viola-Jones Haar cascade to locate the largest face in each image. MediaPipe FaceLandmarker provides facial landmarks for the geometric measurements. A central face region is used for color analysis; the notebook also contains an optional GrabCut-based background-removal step for facial geometry.

If an image cannot be read, or face detection / landmark extraction fails, it is excluded from feature extraction.

### 2. Feature extraction

The notebook builds two feature groups:

- **Colorimetry:** BGR channel statistics, sRGB and linear RGB values, luminance, contrast, saturation, exposure, and related measures.
- **Facial geometry:** eye opening and dimensions, mouth opening and dimensions, mouth-corner angle, and edge-density measurements around facial regions.

The fusion experiment combines the two groups. The notebook ranks individual features with Random Forest feature importance; the saved full-fusion plot currently places `face_y`, `mouth_width`, and `moyenne_lin_R` among the leading features.

### 3. Model comparison and evaluation

The notebook uses a stratified, reproducible **60% train / 20% validation / 20% test** image split (`random_state=42`). It compares a majority-class baseline, scaled Logistic Regression, and a class-balanced Random Forest with 300 trees. Colorimetry-only, geometry-only, and fused feature sets are evaluated; top-*k* feature subsets are also examined.

The saved confusion matrix and feature-importance plot below are existing project outputs. They illustrate one recorded run; reproduce results by running the notebook with the corresponding dataset and environment. The split is at the **image level**, not the subject or recording-session level, so the reported test performance should not be interpreted as proof of generalization to unseen people or recording conditions.

![Saved test confusion matrix for the full colorimetry and geometry fusion model](figures/confusion_rf_fusion_full.png)

*Saved full-fusion test confusion matrix (`pre`, `per`, `post`).*

![Saved Random Forest feature importances for the full fusion model](figures/rf_feature_importance_fusion_full.png)

*Saved feature ranking for the full-fusion Random Forest; color and geometry features are distinguished by color.*

### 4. Temporal and statistical analysis

For the three highest-ranked features, the notebook extracts measurements from sequential frames for the `pre`, `per`, and `post` conditions and for subjects `joel` and `theo`. It generates condition/subject boxplots and time-series plots (including a 10-frame moving average), and calculates two-way ANOVA, Spearman correlations, and RMSSD (root mean square of successive differences).

## Repository structure

```text
├── project.ipynb                         # Main feature, model, and temporal-analysis notebook
├── requirements.txt                      # Core Python dependencies
├── features_for_selection.csv            # Previously extracted classification features
├── features_temporal.csv                 # Previously extracted temporal features
├── dataset_computervision_LECSIN/        # Local image dataset, excluded from Git
│   ├── dataset_squat/
│   ├── dataset_kick_face/
│   └── dataset_kick_side/
├── preprocessing/
│   ├── README.md                         # Frame-balancing preprocessing notes
│   ├── extraction_frames.ipynb           # Uniform frame extraction for squat videos
│   └── downsample_and_extract.ipynb      # Approx. 10 FPS temporal frame extraction
├── figures/                              # Saved full-fusion model figures
└── src/
    ├── figures/                          # Additional model comparison figures
    └── models/                           # Serialized model and MediaPipe task artifacts
```

The main notebook currently focuses on **squat** data. The kick datasets are present in some local copies, but the main notebook does not train a kick-exercise classifier.

> **Dataset availability:** `dataset_computervision_LECSIN/` and image/video files are excluded from version control by `.gitignore`. A fresh clone therefore does not include the image dataset or raw videos. Obtain the project dataset separately before attempting feature extraction or preprocessing. The CSV files are existing feature-table exports; the main notebook rebuilds them from images rather than loading them as its input.

## Setup

Use Python 3.11 or a compatible Python environment, then create and activate a virtual environment from the repository root.

### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt jupyter scikit-learn seaborn statsmodels
```

### macOS / Linux

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt jupyter scikit-learn seaborn statsmodels
```

`requirements.txt` lists the core image and numerical libraries. The additional packages in the install command are also imported by the notebooks for Jupyter, machine learning, visualization, and statistical analysis.

## Launch the notebooks

Run commands from the **repository root** so relative paths resolve as expected.

### Main analysis

```bash
jupyter notebook project.ipynb
```

In Jupyter, select the environment you just created, then use **Kernel -> Restart Kernel and Run All Cells**. To run the feature-extraction and classification sections, first make the squat images available in the path configured near the top of the notebook:

```text
data/
+-- dataset_squat/
    +-- squat_pre/     # *.jpg
    +-- squat_per/     # *.jpg
    +-- squat_post/    # *.jpg
```

The notebook currently sets `FOLDER_FEATURES_SELECTION` to `data/dataset_squat`. If your dataset is stored elsewhere (including under `dataset_computervision_LECSIN/`), either stage the folders in this expected layout or change that notebook setting to the correct local path.

The temporal section additionally expects:

```text
data/
+-- dataset_squat_temporal_analysis/
    +-- squat_pre_joel/
    +-- squat_pre_theo/
    +-- squat_per_joel/
    +-- squat_per_theo/
    +-- squat_post_joel/
    +-- squat_post_theo/
```

The temporal image folders are not included in the repository. The notebook's `FOLDER_TEMPORAL_ANALYSIS` setting must point to them before running the temporal-analysis cells.

### Preprocessing notebooks

```bash
jupyter notebook preprocessing/extraction_frames.ipynb
jupyter notebook preprocessing/downsample_and_extract.ipynb
```

Both preprocessing notebooks look for source MP4 files relative to the notebook's current working directory (normally the repository root). `extraction_frames.ipynb` searches for `squat_pre*.mp4`, `squat_per*.mp4`, and `squat_post*.mp4`, then samples a target amount based on 10% of the smallest group's frame count. `downsample_and_extract.ipynb` expects filenames such as `squat_prejoel.mp4` and `squat_pertheo.mp4`; it samples frames at approximately 10 FPS and creates condition/subject folders. Check each notebook's configuration and output paths before running it on your videos.

## Outputs and reproducibility

Running the main notebook extracts features and writes `features_for_selection.csv` and `features_temporal.csv` in the working directory. It also writes figures under `figures/`. These outputs may be overwritten when the notebook is rerun.

Results depend on the input images, successful face/landmark detection, package versions, and the notebook's local data paths. Keep a record of the dataset version and environment when comparing runs. The checked-in `requirements.txt` is not a complete notebook environment by itself; use the full installation command above.

## Project status and next steps

### Implemented

- Squat-phase labels for pre-exercise, during-exercise, and post-exercise analysis.
- Face detection and landmark-based feature extraction.
- Colorimetry, geometric features, and a fusion-based classification experiment.
- Stratified train/validation/test evaluation, model comparison, and feature-importance analysis.
- Exploratory temporal plots and statistical analyses for two subjects.
- Separate notebooks for uniform frame selection and temporal video downsampling.

### To improve before broader use

- Add a documented, versioned dataset or a small redistributable sample, with data provenance and consent details.
- Align notebook data paths and dependency declarations with a clean-clone workflow.
- Evaluate on subject- or session-held-out splits to test generalization and reduce the risk of near-duplicate frames crossing partitions.
- Add automated checks and a small end-to-end example; provide a prediction script only if batch inference is a project requirement.
- Validate the biological interpretation of visual changes with a larger, more diverse cohort and controlled recording conditions.

## Related project material

- [`preprocessing/README.md`](preprocessing/README.md) - frame-balancing notes and preprocessing assumptions.
- [`Computer_vision.pptx`](Computer_vision.pptx) - project presentation.
- [`STAPS___Cours_4___project___Face_detection_in_sport.pdf`](STAPS___Cours_4___project___Face_detection_in_sport.pdf) - course/project brief.
- [`LICENSE`](LICENSE) - license information.
