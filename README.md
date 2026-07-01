# Sleep Stage Classification from PSG Signals — A Data Mining Project

This is a data mining project that builds an end-to-end pipeline for classifying sleep stages (Wake, N1, N2, N3, REM) from raw polysomnography (PSG) recordings using the [Sleep-EDF Expanded](https://physionet.org/content/sleep-edfx/1.0.0/) dataset. It follows the standard data mining workflow — data acquisition, preprocessing, feature engineering, exploratory data analysis, model building, and evaluation — applied to a real-world physiological signal dataset.

## Project Structure

| File | Purpose |
|---|---|
| `DataCollection.ipynb` | Downloads 40 PSG/hypnogram file pairs (20 female, 20 male subjects) and subject metadata from PhysioNet's Sleep-EDF cassette study, saving them to Google Drive. |
| `SleepStageClassification.ipynb` | Loads the raw EDF files, extracts epoch-level features, runs EDA, trains/evaluates classifiers, and generates final plots and results. |

## Data Mining Process

This project follows the standard data mining pipeline:

1. **Data collection** — raw signal acquisition from a public repository (PhysioNet).
2. **Data cleaning / preprocessing** — subject filtering (age ≥ 50 excluded), trimming of extended wake periods, handling of missing/invalid records.
3. **Feature engineering** — transforming raw time-series EEG/EOG/EMG signals into structured, tabular features (band power via FFT, mean, variance) suitable for mining.
4. **Exploratory data analysis** — distribution analysis, correlation analysis, and dimensionality reduction (PCA) to understand feature-class relationships.
5. **Pattern extraction / classification** — supervised learning with Decision Tree, Random Forest, SVM, and XGBoost to mine predictive patterns linking signal features to sleep stages.
6. **Evaluation** — leave-one-subject-out (LOSO) cross-validation, confusion matrices, and feature importance ranking to assess and interpret the mined patterns.

## Data

- **Source:** [Sleep-EDF Database Expanded](https://physionet.org/content/sleep-edfx/1.0.0/) (PhysioNet), Sleep Cassette study. Files are fetched directly from `https://physionet.org/files/sleep-edfx/1.0.0/sleep-cassette/`.
- **Subjects:** 40 recordings (SC40xx series), spanning healthy subjects without sleep-related medication.
- **Channels used:** two EEG channels (Fpz-Cz, Pz-Oz), EOG, and EMG.
- **Labels:** hypnogram annotations mapped to 5 classes — Wake, N1, N2, N3 (stages 3+4 merged), REM.
- **Metadata:** subject age and sex, pulled from `SC-subjects.xls`.

## Pipeline (`SleepStageClassification.ipynb`)

1. **Setup** — mounts Drive, installs [MNE](https://mne.tools/) for EDF parsing, defines paths and the stage mapping (30-second epochs).
2. **Feature engineering** — for each 30-second epoch, computes:
   - Mean and variance per channel
   - Band power (delta, theta, alpha, beta) via FFT for the two EEG channels
   - Summary statistics (mean/variance) for EOG and EMG
   - Features are cached to disk per recording to avoid recomputation.
3. **Dataset assembly** — merges features with subject metadata (age, sex), drops subjects age ≥ 50, and trims long wake periods at the start/end of each recording (keeping a 60-minute buffer around sleep onset/offset).
   - Final dataset: **109,052 epochs × 43 columns**, with **16 feature columns** used for modeling.
4. **Exploratory Data Analysis:**
   - Sleep stage distribution
   - Recording duration per subject
   - Age and sex distribution of subjects
   - EOG/EMG variance and EEG band power by sleep stage
   - Correlation heatmap of spectral features
   - PCA projection of epoch-level features
   - Example hypnogram for a single subject
5. **Modeling** — trains and evaluates four classifiers under **leave-one-subject-out (LOSO)** cross-validation:
   - Decision Tree
   - Random Forest
   - SVM (RBF kernel)
   - XGBoost
   - Features are standardized per fold; results are aggregated into accuracy, macro/weighted precision, recall, and F1.
6. **Results visualization** — confusion matrix (counts and row-normalized %) for the best-performing model, plus feature importance rankings from Random Forest and XGBoost.

## Results

LOSO cross-validation performance (aggregated across all held-out subjects):

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---|---|---|
| **XGBoost** | **0.778** | **0.686** | **0.772** |
| Random Forest | 0.776 | 0.675 | 0.764 |
| SVM (RBF) | 0.728 | 0.601 | 0.710 |
| Decision Tree | 0.662 | 0.587 | 0.668 |

XGBoost and Random Forest perform best overall. Across all models, **N1** is the hardest stage to classify (low recall, frequently confused with adjacent stages), which is consistent with known difficulty distinguishing N1 in sleep staging literature — it's a brief transitional stage with subtle EEG signatures.

## Requirements

- Python 3
- `mne`, `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `xgboost`

Written for Google Colab, but adaptable to run locally by changing `DATA_DIR` and `OUTPUT_DIR` and removing the Drive-mount cell.

## Usage

1. Run `DataCollection.ipynb` first to download the 40 PSG/hypnogram pairs and subject metadata directly from `https://physionet.org/content/sleep-edfx/1.0.0/` into `DATA_DIR`.
2. Run `SleepStageClassification.ipynb` to build the feature table, explore the data, and train/evaluate the models.

## Notes

- Sleep stages 3 and 4 are merged into a single N3 class, following common convention for the AASM scoring update.
- Subjects age ≥ 50 are excluded from the final dataset.
- A 60-minute wake buffer is retained around the sleep period of each recording; the rest of the extended wake period is trimmed to reduce class imbalance.