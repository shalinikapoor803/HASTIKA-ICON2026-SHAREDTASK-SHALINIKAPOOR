# HASTIKA-ICON2026-SHAREDTASK-SHALINIKAPOOR
Lightweight Linear SVMs for Kannada-English Code-Mixed Hate Speech Detection and Target Classification
# HASTIKA @ ICON 2026

## Character- and Word-Level Linear SVMs for Hate Speech Detection and Target-Category Classification in Kannada-English Code-Mixed Text

This repository contains the implementation of the accepted system description paper for the HASTIKA Shared Task at ICON 2026.

The project investigates computationally efficient machine-learning approaches for hate speech detection and target-category classification in Kannada-English code-mixed social media text.

## Tasks

**Task A — Binary Hate Speech Detection**

Classifies comments as Hate or Non-Hate.

The proposed system combines:
- TF-IDF character-level features
- TF-IDF word-level features
- Linear Support Vector Machines
- Five-fold stratified out-of-fold predictions
- Weighted ensemble scores and the threshold optimization

**Task B — Target-Category Classification**

Classifies hateful comments into six categories:
- Gender
- Political
- Religion
- Geo-political
- Violence
- Others

The proposed system uses TF-IDF `char_wb` n-grams and a class-weighted Linear SVM.

## Official Shared Task Results

| Metric | Task A | Task B |
|---|---|---|
| Accuracy | 0.801 | 0.699 |
| Macro-F1 | 0.801 | 0.624 |
| Leaderboard Rank | 15/31 | 16/29 |

## Repository Structure

- `notebook/` — Model implementation and experiments and dataset access instructions
- `results/` — Prediction outputs
- `figures/` — Experimental visualizations

## Dataset

This project uses the HASTIKA dataset for Kannada-English code-mixed hate speech and target identification.

The notebook expects these CSV files in the working directory:

- `binary_train.csv`
- `hastika_binary_test.csv`
- `multiclass_train.csv`
- `hastika_multiclass_test.csv`

## Running the Notebook

Open `notebooks/HASTIKA_WorkingCodes.ipynb` using Jupyter Notebook or Google Colab.

Ensure the four dataset files are available in the notebook's working directory before execution.

The notebook generates Task A and Task B prediction CSVs and diagnostic visualizations.

## Reproducibility

- Random seed: 42
- Task A: Five-fold stratified out-of-fold training
- Task B: Class-weighted Linear SVM
- Primary evaluation metric: Macro-F1

## Dataset Citation

Kavatagi, S., & Rachh, R. (2025). HASTIKA: hate speech and target identification in Kannada-English code-mixed text. *Language Resources and Evaluation, 59*, 2811–2856.

https://doi.org/10.1007/s10579-025-09836-1

## Author

Shalini Kapoor

Manipal Institute of Technology, Manipal, Manipal Academy of Higher Education, India.

## Acknowledgment

We thank the organizers of HASTIKA @ ICON 2026 for providing the shared-task dataset and evaluation framework.
