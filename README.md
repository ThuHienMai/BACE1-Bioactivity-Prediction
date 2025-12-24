# BACE1-Inhibitor-Bioactivity-Prediction

Pipeline for predicting BACE1 inhibitor bioactivity using curated ChEMBL data, molecular descriptors, and regression models.

## Project summary

- Objective: predict pIC50 for BACE1 inhibitors and compare model performance.
- Data source: ChEMBL bioactivity records (IC50). 
- Methods: RDKit Lipinski descriptors, PaDEL fingerprints, Random Forest regression, and LazyRegressor comparison.

## Project structure

```
BACE1-Inhibitor-Bioactivity-Prediction/
  data/
    raw/          # Raw input data
    processed/    # Curated data and feature tables
  images/         # Saved plots from notebooks
  notebooks/      # Numbered workflow notebooks
  tools/          # PaDEL tooling and fingerprint resources
  environment.yml # Conda environment
  README.md
  .gitignore
```

## Data and outputs

- `data/raw/`: source inputs
- `data/processed/`: tables and intermediate outputs 
- `images/`: saved plots from notebooks 

## Notebooks

Run these in order:

1. `notebooks/01_data_collection.ipynb`
2. `notebooks/02_eda.ipynb`
3. `notebooks/03_descriptor_calculation.ipynb`
4. `notebooks/04_model_building.ipynb`
5. `notebooks/05_model_comparison.ipynb`

## Setup

```
conda env create -f environment.yml
conda activate bace1
jupyter lab
```

## Notes for rerunning

- Paths in notebooks are relative to the `notebooks/` folder (for example `../data/processed/...`), so run them from the project root in Jupyter.
- Descriptor fingerprints are read from `data/processed/descriptors_output.csv`. To regenerate them, use the PaDEL tools in `tools/` (Java required).
- Data collection uses the ChEMBL web service and can be slow or rate-limited.

## Tools

PaDEL resources are kept in `tools/` (for example: `padel.sh`, `padel.zip`, `PubchemFingerprinter.xml`).
