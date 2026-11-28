# TMLPP
## Transparent Machine Learning for Perovskite Photovoltaics: Quantifying Parameter Sensitivity via SHAP and LIME Explanations

<p align="center">
  <strong>An Explainable Machine Learning Framework for Physics-Guided Perovskite Solar Cell Optimization</strong>
</p>

<p align="center">
  <a href="https://github.com/arman-daliri/TMLPP">
    <img src="https://img.shields.io/badge/Project-TMLPP-blue?style=for-the-badge" alt="Project">
  </a>
  <img src="https://img.shields.io/badge/Conference-RESET2026-success?style=for-the-badge" alt="RESET2026">
  <img src="https://img.shields.io/badge/Model-CatBoost-orange?style=for-the-badge" alt="CatBoost">
  <img src="https://img.shields.io/badge/Explainability-SHAP%20%7C%20LIME-purple?style=for-the-badge" alt="Explainability">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  </a>
</p>

---

## 📌 Overview

**TMLPP** is an explainable machine learning framework developed to investigate, quantify, and interpret the influence of structural and interfacial parameters on the photovoltaic performance of perovskite solar cells (PSCs).

This project integrates physics-based numerical simulations using **SCAPS-1D** with **CatBoost regression**, **SHAP (SHapley Additive exPlanations)**, and **LIME (Local Interpretable Model-agnostic Explanations)** to provide transparent, data-driven insights into the performance-governing mechanisms of perovskite photovoltaic devices.

Unlike conventional parameter-by-parameter optimization approaches, TMLPP employs multivariate analysis to investigate the coupled effects of absorber thickness, charge transport layer thicknesses, and interfacial defect densities on key photovoltaic performance indicators.

The framework focuses on identifying the most influential device parameters, understanding their local and global contributions, and establishing a quantitative basis for physics-guided photovoltaic device optimization.

## 🏆 Research Publication

This work has been accepted for presentation at:

**2026 Renewable Energy Systems and Emerging Technologies (RESET2026)**

- **Date:** December 16, 2026
- **Venue:** Qom University of Technology (QUT), Qom, Iran
- **Authors:** Arman Daliri and Ali Mahjoory

### Research Paper

**Transparent Machine Learning for Perovskite Photovoltaics: Quantifying Parameter Sensitivity via SHAP and LIME Explanations**

📄 [Read the Research Paper](https://github.com/arman-daliri/TMLPP)

💻 [Explore the Source Code](https://github.com/arman-daliri/TMLPP)

---

## 🔬 Research Methodology

The proposed framework consists of four main stages:

### 1. Physics-Based Device Simulation

Perovskite solar cell configurations are numerically modeled using the **Solar Cell Capacitance Simulator (SCAPS-1D)**.

The investigated device architecture incorporates:

| Layer | Material |
|---|---|
| Hole Transport Layer (HTL) | PEDOT:PSS |
| Electron Transport Layer (ETL) | TiO₂ |
| Active Absorber Layer | MAPbI₃ / Cs₂AgBi₀.₇₅Sb₀.₂₅Br₆ |

The following structural and interfacial parameters are systematically varied:

- Perovskite absorber thickness
- Electron transport layer thickness
- Hole transport layer thickness
- Perovskite/ETL interfacial defect density
- Perovskite/HTL interfacial defect density

A computational dataset containing **1,724 SCAPS-1D simulation samples** is generated through systematic parametric sweeps.

### 2. Machine Learning-Based Prediction

A CatBoost regression framework is developed to predict four photovoltaic figures of merit:

- Short-Circuit Current Density (Jsc)
- Open-Circuit Voltage (Voc)
- Fill Factor (FF)
- Power Conversion Efficiency (PCE)

The dataset is divided into training and testing subsets using a stratified 80:20 split:

| Dataset | Samples | Percentage |
|---|---:|---:|
| Training | 1,379 | 80% |
| Testing | 345 | 20% |
| **Total** | **1,724** | **100%** |

The PCE target is used for quantile-based stratification to preserve its distribution across the two subsets.

### 3. Explainable Machine Learning

To move beyond black-box predictions, two complementary explainability techniques are employed.

**SHAP – Global Interpretability**

SHAP quantifies the contribution of individual features to model predictions across the dataset, revealing global feature importance and the direction of their influence.

**LIME – Local Interpretability**

LIME explains individual predictions by identifying the most influential parameters for representative device configurations.

### 4. Statistical Correlation Analysis

Pearson correlation analysis is employed to investigate linear relationships between device parameters and photovoltaic performance indicators.

Combining correlation analysis with SHAP and LIME provides complementary statistical and model-based perspectives on parameter sensitivity.

---

## 📊 Key Results

### CatBoost Prediction Performance

The CatBoost models demonstrate exceptionally high predictive accuracy across all four photovoltaic targets.

| Target | MAE | RMSE | R² | MAPE (%) |
|---|---:|---:|---:|---:|
| Jsc | 0.01670 | 0.03508 | 0.999935 | 0.1201 |
| Voc | 0.00043 | 0.00066 | 0.999989 | 0.0382 |
| FF | 0.01795 | 0.03090 | 0.999860 | 0.0212 |
| PCE | 0.01935 | 0.04074 | 0.999836 | 0.1379 |

These results indicate excellent agreement between the simulated and predicted photovoltaic outputs on the evaluated test split.

### Major Physical Insights

The combined statistical and explainability analyses reveal three fundamental findings:

**1. Perovskite Absorber Thickness is the Primary Driver of Photovoltaic Efficiency**

Perovskite thickness exhibits the strongest positive correlation with PCE (r = 0.77) and plays a dominant role in determining photocurrent generation.

Increasing absorber thickness enhances photon absorption and increases Jsc. However, excessively thick absorbers introduce additional transport and recombination losses that can slightly reduce FF.

**2. Perovskite/ETL Interfacial Defects are a Critical Performance Bottleneck**

Interfacial defect density at the perovskite/ETL junction negatively influences Voc, FF, and PCE.

This behavior highlights the importance of controlling trap-assisted Shockley–Read–Hall (SRH) recombination at the front heterojunction.

**3. Transport Layer Thicknesses Have Limited Linear Influence**

Within the investigated parameter ranges, variations in ETL and HTL thickness exhibit relatively weak linear correlations with photovoltaic performance.

This finding suggests comparatively broad design margins for charge transport layer thicknesses in the simulated configurations.

---

## 🧰 Repository Structure

```text
TMLPP/
│
├── TMLPP.ipynb       # Machine learning and explainability workflow
├── Data1-XML.xlsx    # Computational dataset
├── LICENSE           # MIT License
└── README.md          # Project documentation
```

### Main Components

| File | Description |
|---|---|
| `TMLPP.ipynb` | Jupyter Notebook containing the machine learning implementation and analysis |
| `Data1-XML.xlsx` | Dataset used for the computational analysis |
| `LICENSE` | MIT open-source license |

---

## 🚀 Getting Started

### Prerequisites

The project uses a Python-based Jupyter Notebook workflow.

You will need:

- Python 3.x
- Jupyter Notebook
- The dependencies required by the notebook

### 1. Clone the Repository

```bash
git clone https://github.com/arman-daliri/TMLPP.git
cd TMLPP
```

### 2. Set Up Jupyter Notebook

```bash
pip install notebook
```

### 3. Launch the Notebook

```bash
jupyter notebook TMLPP.ipynb
```

### 4. Run the Analysis

Open `TMLPP.ipynb` and execute the notebook cells sequentially.

The notebook and accompanying dataset provide the computational materials for exploring the predictive modeling and explainability workflow.

For reproducing the original SCAPS-1D simulations, the corresponding device simulation software and material configurations are required. The supplied dataset can be used independently for the subsequent machine learning analysis.

---

## 📈 Explainability and Visualization

The proposed framework investigates model behavior through complementary visualization techniques:

| Technique | Purpose |
|---|---|
| Actual vs. Predicted Plots | Evaluate predictive performance |
| Pearson Correlation Heatmap | Identify linear parameter relationships |
| LIME Feature Contributions | Interpret individual predictions |
| SHAP Summary Plots | Quantify global feature contributions |
| Calibration Curve | Examine agreement between predicted and observed values |

These analyses provide insights into the relationship between device architecture, interfacial recombination, and photovoltaic performance.

---

## ⚠️ Scope and Limitations

The reported results are based on a computationally generated dataset and a single stratified train–test partition.

Although the models achieve excellent predictive accuracy, further validation using repeated data splits and independent simulation or experimental datasets would be valuable for assessing generalization.

Similarly, the stability of SHAP and LIME explanations across multiple random seeds and representative samples requires additional quantitative investigation.

The findings should therefore be interpreted within the investigated device configurations and parameter ranges.

---

## 📚 Citation

If you use this repository or build upon this research in your work, please cite the following paper:

**Arman Daliri and Ali Mahjoory**, "Transparent Machine Learning for Perovskite Photovoltaics: Quantifying Parameter Sensitivity via SHAP and LIME Explanations," 2026 Renewable Energy Systems and Emerging Technologies (RESET2026), Qom University of Technology, Qom, Iran, December 16, 2026.

### BibTeX

```bibtex
@inproceedings{daliri2026transparent,
  title={Transparent Machine Learning for Perovskite
         Photovoltaics: Quantifying Parameter Sensitivity
         via SHAP and LIME Explanations},
  author={Daliri, Arman and Mahjoory, Ali},
  booktitle={2026 Renewable Energy Systems and
             Emerging Technologies (RESET2026)},
  year={2026},
  organization={Qom University of Technology}
}
```

---

## 👨‍🔬 Authors

**Arman Daliri**

- Department of Computer Engineering
- Karaj Branch, Islamic Azad University, Karaj, Iran
- Email: A.Daliri@iau.ac.ir
- ORCID: [0000-0002-0398-3052](https://orcid.org/0000-0002-0398-3052)

**Ali Mahjoory**

- School of Electrical and Computer Engineering
- College of Engineering, University of Tehran, Tehran, Iran
- Email: Mahjoory@ut.ac.ir
- ORCID: [0000-0003-4059-3923](https://orcid.org/0000-0003-4059-3923)

---

## 📄 License

This project is distributed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>TMLPP — Making Perovskite Photovoltaics More Interpretable, Predictable, and Optimizable.</strong>
</p>

<p align="center">
  If you find this research useful, consider giving this repository a ⭐ on GitHub.
</p>
