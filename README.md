# CICIoT2023: Interpretable ML and AES-GCM Security

Research implementation for NS312 Information Security (Theory), by Muhammad Anas and Hafsa Zahoor.

## Run in Google Colab
1. Open https://colab.research.google.com/ and use **File → Upload notebook**. Select `CICIoT2023_ML_AES_Research.ipynb`.
2. Select a Python 3 CPU runtime. Run the dependency installation cell (restart if prompted).
3. Upload the supplied `ClassWise_Labeled_Balanced_Dataset(1).csv` in the Files sidebar, or use the notebook upload prompt. The original filename without `(1)` is also accepted.
4. Choose **Runtime → Run all**. Let each cell complete in order. Do not change parameters after observing holdout scores.
5. Download `CICIoT2023_research_results.zip` from the Files sidebar or uncomment the download command in the last code cell.

## Data
- Balanced derivative: https://www.kaggle.com/datasets/raqeeb24/classwise-balanced-ciciot-2023
- Original: https://www.unb.ca/cic/datasets/iotdataset-2023.html
- Original dataset paper: https://doi.org/10.3390/s23135941

The raw dataset is not bundled in the repository package. Verify the source license and any original dataset reuse conditions before redistributing it. The notebook records the SHA-256 of the actual file and the exact split indices.

## Outputs
- `figures/`: six main experimental graphs (PNG and SVG).
- `tables/`: six main machine-readable results tables.
- `supplement/`: full class profiles, model-selection results, confusion matrices, statistical tests, stability measures, security checks and benchmark replicates.
- `metrics/`: dataset fingerprint, splits, predictions, package versions and experiment manifest.

For the IEEE paper, place each figure within a single column. Select only essential columns and rows from the full CSV tables, with remaining values available in the supplementary results. The code does not fabricate or hardcode performance results.

## Common troubleshooting
- `FileNotFoundError` / upload prompt: upload exactly one CSV and rerun the data-loading cell.
- `ModuleNotFoundError`: run the dependency installation cell; restart the runtime if necessary.
- Runtime reset: re-upload the dataset, then run all cells again. Colab's local storage is temporary.
- Long model-training cell: CPU cross-validation trains many models; its printed progress indicates completed searches. Do not repeatedly restart the cell.
- An assertion or traceback: stop and inspect the specific failing cell; do not remove verification assertions to force success. Record the error and package versions.

## Methodological limitations
Group-aware splits prevent exact observed feature-vector overlap, not all device/time/session dependence. The balanced subset is not representative of real-world traffic prevalence. SHAP is attribution, not causal explanation. AES-GCM protects bytes and detects tampering; it does not prevent network attacks, provide availability, or prevent replay. Benchmarks are local CPU timings, not live IoT device latency. Keys are ephemeral and never exported.

## GitHub publication
Create a repository, upload the notebook, README, requirements and generated results. Do not upload secret keys or the raw dataset without confirming permission. Only after the repository is published and links verified, insert its URL and direct notebook URL in the paper's Data Availability and Code Availability sections. No live repository has been created by this package.
