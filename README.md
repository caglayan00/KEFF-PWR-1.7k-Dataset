![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Engine](https://img.shields.io/badge/engine-OpenMC-orange) ![Task](https://img.shields.io/badge/task-Anomaly%20Detection-red)

**An open-source, synthetic nuclear reactor physics dataset for Machine Learning benchmarking.**

---

### ⚠️ ENGINEERING DISCLAIMER
> **THIS DATASET IS NOT FOR SAFETY ANALYSIS.**
>
> This dataset was generated using **low-fidelity Monte Carlo simulations** (600 particles/batch) to intentionally introduce statistical noise. It does **NOT** meet the convergence criteria (NQA-1) required for nuclear licensing or critical safety calculations.
>
> It is designed strictly as a **"Sandbox" for Machine Learning researchers** to test algorithm robustness against noisy physical data.

---

**KEFF-PWR-1.7k** is a micro-batch release from **KEFF Data**. We built this to bridge the gap between nuclear engineering principles and modern data science. It provides a ground truth for testing regression and classification models in reactor physics.

## 📊 Dataset Specifications
* **Volume:** 1,747 Simulations
* **Physics Engine:** [OpenMC](https://docs.openmc.org/) (Continuous-energy Monte Carlo)
* **Geometry:** Standard PWR Pin-Cell (Infinite Lattice)
* **Fuel:** UO2 (Enrichment 2.0% - 4.95%)
* **Moderator:** Borated Water (0 - 2000 ppm)
* **Cladding:** Zircaloy-4

## 🎯 The Challenge: "Hidden Voiding"
This is not just random data. We have injected a specific physical anomaly into the dataset to serve as a classification target.

* **Normal Operation:** Moderator density at **0.74 g/cm³** (~300°C, 15.5 MPa).
* **The Anomaly:** Hidden "Voiding" events where density drops to **0.60 g/cm³** (simulating localized boiling or pressure loss).
* **Prevalence:** ~7.5% of the dataset consists of these anomalies.

**The ML Goal:** Can your model detect the `Is_Anomaly` flag purely by analyzing the relationship between `Enrichment`, `Boron`, and `k_eff`, despite the high statistical noise?

## 📂 File Structure
The main file is `KEFF_PWR_1.7k_Dataset.csv`.

| Column | Unit | Description |
| :--- | :--- | :--- |
| `ID` | Integer | Unique simulation index. |
| `Enrichment` | % wt | Uranium-235 enrichment percentage. |
| `Boron_ppm` | ppm | Soluble boron concentration in the moderator. |
| `Fuel_Temp` | Kelvin | Fuel temperature (Doppler broadening effect). |
| `Is_Anomaly` | Boolean | **Target Label.** `True` if voiding occurred, `False` if normal. |
| `k_eff` | Float | Effective multiplication factor (Reactivity). |
| `Uncertainty` | Float | Standard deviation of the Monte Carlo run. |

## 🛠️ Quick Start
```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load the data
df = pd.read_csv("KEFF_PWR_1.7k_Dataset.csv")

# Visualize the Physics
plt.figure(figsize=(10, 6))
sns.scatterplot(
    data=df, 
    x="Enrichment", 
    y="k_eff", 
    hue="Is_Anomaly", 
    alpha=0.6,
    palette={False: "blue", True: "red"}
)
plt.title("KEFF-PWR-1.7k: Enrichment vs Reactivity")
plt.show()
```

## 📜 License
This project is licensed under the MIT License - free to use for research, education, and commercial prototyping.
