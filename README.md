# Lightweight Explainable Intrusion Detection in UAV Swarm Networks Using Tree Ensembles and SHAP

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Dataset: UAVIDS-2025](https://img.shields.io/badge/Dataset-UAVIDS--2025-orange.svg)](https://doi.org/10.5281/zenodo.15336998)

Reproducible experimental pipeline, edge-efficiency benchmarks, and TreeSHAP explainability artifacts for **Lightweight Explainable Intrusion Detection in UAV Swarm Networks Using Tree Ensembles and SHAP**.

---

## Overview

Unmanned Aerial Vehicle (UAV) swarms communicate over dynamic, resource-constrained wireless ad-hoc links vulnerable to routing-layer cyberattacks (`Blackhole`, `Wormhole`, `Sybil`, and `Flooding`). This repository provides a leakage-free, lightweight machine learning pipeline designed for onboard flight companion computers:

1. **Anti-Leakage Behavioral Preprocessing:** Strips `FlowID`, `SrcAddr`, `SrcPort`, `DstAddr`, and `DstPort` prior to training so classifiers generalize across **17 pure behavioral flow features** rather than memorizing simulated node IP identities.
2. **Multi-Seed Edge Profiling (`Seeds = 42, 100, 2026`):** Evaluates detection performance alongside batch inference latency (`ms` per 1,000 flows) and serialized memory footprint (`KB`).
3. **Mutual Information Feature Ablation:** Measures accuracy and latency retention across compact feature subsets ($K \in \{3, 5, 8, 12, 17\}$).
4. **Global & Class-Level TreeSHAP Explainability:** Maps model predictions back to physical network-layer indicators (`PacketDropRate`, `TxByteRate/s`, `MeanPacketSize`).

---

## Repository Structure

```text
Explainable-UAV-Swarm-IDS/
├── Explainable_UAV_Swarm_IDS.ipynb   # Complete end-to-end Google Colab / Jupyter notebook
├── table1_benchmark.csv              # 3-seed model comparison (Accuracy, Macro-F1, Latency, Size)
├── table2_per_class.txt              # Per-class precision, recall, and F1 breakdown
├── table3_ablation.csv               # Mutual Information Top-K feature ablation results
├── table4_shap_importance.csv        # Global Mean |SHAP| feature rankings
├── mi_feature_ranking.csv            # Full Mutual Information scores across 17 features
├── raw_3seed_runs.csv                # Per-seed raw metrics across all 6 models
├── fig1_confusion_matrix.png         # Normalized confusion matrix (300 DPI)
├── fig2_ablation_tradeoff.png        # Feature ablation F1 vs. inference latency curve (300 DPI)
├── fig3_shap_global.png              # Global stacked Mean |SHAP| attribution chart (300 DPI)
├── requirements.txt                  # Python package dependencies
└── README.md
```

---

## Benchmark Results (`UAVIDS-2025`, 122,171 Flows)

### Table I: Three-Seed Classification & Edge Footprint Comparison
| Model | Accuracy (%) | Macro Precision (%) | Macro Recall (%) | Macro F1 (%) | Macro ROC-AUC | Latency (ms/1k) | Size (KB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | `95.31 ± 0.16` | `95.86 ± 0.13` | `95.54 ± 0.15` | `95.55 ± 0.15` | `0.9964 ± 0.0002` | `13.94` | `40,412.1` |
| **LightGBM** | `95.28 ± 0.10` | `95.70 ± 0.09` | `95.51 ± 0.09` | `95.52 ± 0.10` | `0.9966 ± 0.0002` | `73.32` | `6,745.8` |
| **XGBoost** | `95.20 ± 0.11` | `95.66 ± 0.10` | `95.43 ± 0.10` | `95.44 ± 0.10` | `0.9966 ± 0.0002` | `22.94` | `4,164.1` |
| **HistGradientBoosting** | `95.18 ± 0.06` | `95.61 ± 0.06` | `95.41 ± 0.06` | `95.42 ± 0.07` | `0.9966 ± 0.0002` | `88.21` | `3,093.0` |
| **Decision Tree** | `94.54 ± 0.25` | `95.03 ± 0.21` | `94.76 ± 0.24` | `94.78 ± 0.25` | `0.9887 ± 0.0008` | `0.30` | `210.1` |
| **MLP Neural Net** | `92.96 ± 0.17` | `93.47 ± 0.32` | `93.10 ± 0.17` | `93.14 ± 0.18` | `0.9941 ± 0.0002` | `2.39` | `264.3` |

### Key Takeaways
- **Balanced Edge Deployment (`XGBoost`):** Matches Random Forest within `0.11%` Macro-F1 (`95.44%` vs. `95.55%`) while cutting memory footprint by **9.7×** (`4,164.1 KB` vs. `40,412.1 KB`).
- **Ultra-Constrained Microcontrollers (`Decision Tree`):** Achieves `94.78%` Macro-F1 in **210.1 KB** with **0.30 ms** latency per 1,000 flows (`0.3 µs`/flow).
- **Feature Compression:** Selecting the top **8 to 12** Mutual Information features preserves `95.47%` to `95.69%` Macro-F1 with zero accuracy loss.

---

## Visual Results

### Confusion Matrix & Edge Compression Trade-Off
| Normalized Confusion Matrix | Feature Ablation Trade-Off |
| :---: | :---: |
| ![Confusion Matrix](fig1_confusion_matrix.png) | ![Ablation Trade-Off](fig2_ablation_tradeoff.png) |

### Global TreeSHAP Feature Attribution
![Global SHAP Attribution](fig3_shap_global.png)

---

## Quickstart & Reproduction

1. **Clone the repository and install dependencies:**
   ```bash
   git clone [https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS.git](https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS.git)
   cd Explainable-UAV-Swarm-IDS
   pip install -r requirements.txt
   ```

2. **Download the dataset:**
   Obtain `UAVIDS-2025.csv` from Zenodo (`DOI: 10.5281/zenodo.15336998`) and place it in the repository root directory.

3. **Run the experiment notebook:**
   Open `Explainable_UAV_Swarm_IDS.ipynb` in Jupyter or Google Colab and execute all cells to regenerate all tables (`.csv`/`.txt`) and 300 DPI figures (`.png`).

---

## Citation

If you use this codebase or experimental pipeline in your research, please cite:

```bibtex
@inproceedings{singh2026uavids,
  author    = {Sachin Kumar Singh},
  title     = {Lightweight Explainable Intrusion Detection in UAV Swarm Networks Using Tree Ensembles and SHAP},
  year      = {2026},
  note      = {Code available at: [https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS](https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS)}
}
```
