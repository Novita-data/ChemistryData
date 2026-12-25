# ChemistryData

# Aqueous Solubility Baseline (ESOL) — Cheminformatics Starter

An exploratory dry-lab project connecting MSc Chemistry fundamentals with tabular machine learning using **RDKit** and **scikit-learn**.

## Objective
Build a reproducible baseline to predict aqueous solubility ($\log S$) from molecular SMILES structures and inspect where errors occur relative to lipophilicity (`MolLogP`).

## Method
- Parsed and validated SMILES strings using `RDKit` (`Chem.MolFromSmiles`), keeping valid molecules (1,128 in the Delaney/ESOL dataset).
- Computed physicochemical descriptors (`MolWt`, `MolLogP`, `TPSA`, `HBD`, `HBA`, `RotBonds`, `Rings`) and Morgan fingerprints (`radius=2`, `fpSize=1024`).
- Trained a baseline `RandomForestRegressor` (with `Ridge` and `ExtraTreesRegressor` comparisons) and evaluated using `RMSE`, `MAE`, $R^2$, parity plots, and residual checks.
- Added a basic multi-fragment/salt check (`.` in SMILES) and inspected worst-error molecules.

## Limitations
- **Split strategy:** Uses a random train/test split rather than scaffold splitting, so structural leakage can inflate scores.
- **Structure curation:** Flags salts/fragments rather than running full tautomer/charge normalization.
- **Domain scope:** No applicability-domain (Tanimoto similarity) threshold yet; experimental pH, temperature, and assay variability are not modeled.
- **Drafting note:** Starter pipeline drafted with AI assistance; outputs, plots, and chemical interpretations were manually reviewed.
