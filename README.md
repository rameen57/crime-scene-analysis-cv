# crime-scene-analysis-cv

Computer-vision preprocessing pipeline for video violence-detection datasets. The included Phase 1 notebook inspects the dataset folders, extracts and visualizes video frames, validates preprocessing on sample videos, and builds a metadata CSV for later model development.

> **Scope note:** this repository currently contains the Phase 1 preprocessing notebook only. Model training and inference notebooks are not included.

## Repository contents

```
notebooks/phase1-preprocessing-pipeline.ipynb   # Phase 1 preprocessing pipeline
data/README.md                                  # Dataset download links
.gitignore
README.md
```

## Datasets

The datasets are **not stored in this repository** because of their size. Download both from Kaggle:

- **SCVD - SmartCity CCTV Violence Detection Dataset:** <https://www.kaggle.com/datasets/toluwaniaremu/smartcity-cctv-violence-detection-dataset-scvd>
- **RLVD - Real Life Violence Situations Dataset:** <https://www.kaggle.com/datasets/mohamedmustafa/real-life-violence-situations-dataset>

The notebook was written for Kaggle and uses these input locations:

- RLVD: `/kaggle/input/datasets/mohamedmustafa/real-life-violence-situations-dataset`
- SCVD: `/kaggle/input/datasets/toluwaniaremu/smartcity-cctv-violence-detection-dataset-scvd`

## Requirements

- Python 3.10 or newer
- Visual Studio Code with the **Python** and **Jupyter** extensions
- Python packages: `opencv-python`, `numpy`, `pandas`, `matplotlib`, `ipykernel`
- Both Kaggle datasets downloaded and extracted locally, or a Kaggle notebook with both datasets attached

No GPU is required for this preprocessing notebook.

## How to run in VS Code

1. Clone and open the project:

   ```bash
   git clone https://github.com/rameen57/crime-scene-analysis-cv.git
   cd crime-scene-analysis-cv
   code .
   ```

2. Download both datasets from the Kaggle links above and extract them to a local folder (for example `data/RLVD` and `data/SCVD`). Keep the internal folder layout unchanged.

3. Open the Extensions view (`Ctrl+Shift+X`) and install the **Python** and **Jupyter** extensions if they are not installed.

4. Open the integrated terminal (**Terminal > New Terminal**) and set up the environment:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   # source .venv/bin/activate
   python -m pip install opencv-python numpy pandas matplotlib ipykernel
   ```

   If PowerShell blocks the activation script, run `.venv\Scripts\activate` in Command Prompt instead, or run the commands with `.venv\Scripts\python.exe` directly.

5. Open `notebooks/phase1-preprocessing-pipeline.ipynb`, click **Select Kernel** in the top-right corner, and choose the `.venv` Python interpreter (install `ipykernel` if VS Code asks).

6. Set the dataset paths before running the cells. The later cells reference `RLVD_PATH` and `SCVD_PATH`, but these variables are **not defined anywhere in the committed notebook**, so add a cell near the top (for example, after the imports) with your local paths:

   ```python
   RLVD_PATH = r"C:\path\to\real-life-violence-situations-dataset"
   SCVD_PATH = r"C:\path\to\smartcity-cctv-violence-detection-dataset-scvd"
   ```

   Optionally update the `paths` list in the first cell, which is only used to print the folder tree.

7. Click **Run All** and run the cells from top to bottom. The notebook extracts 16 evenly spaced frames per video, resizes them to 224x224, normalizes pixel values to `[0, 1]`, checks preprocessing on a sample from every dataset/split/class group, and saves a metadata file named `dataset_metadata.csv` in the working directory.

## Notes

- Running the notebook as-is from this repository will fail with `NameError` for `RLVD_PATH` / `SCVD_PATH` until you add those variables (step 6).
- To run on Kaggle instead, attach both datasets to the Kaggle notebook; the `/kaggle/input/...` paths in the notebook are intended for that environment.
- SCVD uses a `Split/Class/video.avi` folder layout and RLVD uses a `Class/video.mp4` layout; the notebook handles both structures.
- Do not commit the datasets or extracted frames; they are large and are not part of the repository.
