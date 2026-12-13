# AI-Based Neutron Spectrum Unfolding

A machine-learning approach to reconstruct neutron energy spectra from Bonner Sphere Spectrometer (BSS) detector counts.

## Overview

Neutron spectrum unfolding is an inverse problem: a finite set of detector measurements must be used to estimate an underlying neutron energy distribution. This project formulates the task as a supervised multi-output regression problem.

The work was carried out during an internship at the **Nuclear Research Center of Algiers (CRNA)**, in the Division of Radiobiology and Dosimetry of Ionizing Radiation.

## Problem formulation

The model maps:

- **Input:** 12-channel BSS detector count vector.
- **Output:** neutron spectrum represented by 104 energy bins.

The underlying measurement model is expressed as a Fredholm integral equation of the first kind. Since the inverse problem is ill-posed, the project investigates a data-driven approximation from detector counts to neutron fluence.

## Dataset preparation

The initial spectra were collected from **IAEA Technical Report Series TRS-403**.

The preparation pipeline included:

1. Interpolation to a uniform energy discretization of 10 bins per decade.
2. Conversion from lethargy representation to standard differential spectra.
3. Computation of detector counts using the BSS response matrix supplied by EURADOS.
4. Visual inspection and cleaning: 114 initial spectra were reviewed and 54 non-representative spectra removed, leaving 60.
5. Data augmentation using Gaussian noise, smoothing, peak scaling, and multiplicative noise.
6. Dataset expansion with 40 additional representative spectra from TRS-403, resulting in 100 representative spectra.

The report describes five independent EURADOS comparison test cases: two positions in a medical LINAC field, an Am-Be workplace field, a moderated Am-Be calibration-room field, and a nuclear-plant skyshine field.

## Model

The project uses **XGBoost gradient-boosted regression trees**. Since the target contains 104 output bins, a separate regression model is trained for each energy bin and the predictions are combined into a spectrum.

Hyperparameters were optimized with **Optuna**. The selected configuration reported in the internship report is:

| Parameter | Value |
|---|---:|
| Estimators | 300 |
| Maximum depth | 6 |
| Learning rate | 0.05 |
| Subsample | 0.8 |
| Column sampling by tree | 0.8 |
| Tree method | Histogram-based |

Spectra were unit-normalized before training.

## Evaluation

Evaluation includes the coefficient of determination (**R²**) and relative differences between predicted and reference fluence over:

- Thermal: E < 0.4 eV
- Epithermal: 0.4 ≤ E < 10⁵ eV
- Fast: E ≥ 10⁵ eV
- Total spectrum: all 104 bins

The report compares four dataset stages: raw, cleaned, augmented, and expanded.

### Reported results

For the two illustrated reference cases (LINAC and Skyshine), the expanded dataset produced the strongest reported spectrum-shape agreement, with **R² = 0.84** and **R² = 0.75**, respectively.

Relative differences for the expanded dataset:

| Region | LINAC | Skyshine |
|---|---:|---:|
| Thermal | -24.79% | 2.47% |
| Epithermal | 24.07% | -3.08% |
| Fast | 3.15% | 3.04% |
| Total | 0.27% | 0.42% |

These values are taken from the report's comparison table; performance varies by energy region and test case.

## Web application

The trained model was deployed as a **Flask** web application and hosted on Render. The interface supports uploading detector counts in CSV format, generating a reconstructed spectrum, previewing the prediction, visualizing the spectrum, and downloading results.

Project demo: https://spectrum-unfolding-app-3.onrender.com/

## Technologies

- Python
- XGBoost
- Optuna
- Flask
- Machine learning regression
- Scientific data preprocessing and visualization

## Repository contents

The accompanying project repository/report identifies these notebooks:

- `Data_Preprocessing.ipynb` — data preparation.
- `Methods&Results.ipynb` — model methodology and experimental results.
- `Internshipreport.pdf` — internship report documenting the project.

Exact package versions and a complete dependency list are not specified here. Consult the project files before creating an environment.

## Context

- **Host institution:** Nuclear Research Center of Algiers (CRNA)
- **Supervisor:** Bouchama Lazhar
- **Training period:** September 6 – October 4, 2025
