# Patient Subgroup Discovery — Unsupervised Learning Battle

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-orange?logo=scikit-learn)
![UMAP](https://img.shields.io/badge/UMAP-0.5-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20%2F%20Personalised%20Medicine-red)
![Type](https://img.shields.io/badge/Type-Unsupervised%20Learning-purple)

> **K-Means · DBSCAN · Hierarchical (Ward) · PCA · UMAP**  
> With silhouette analysis · cluster stability testing · clinical radar charts · personalised medicine framing

**[View Kaggle Notebook](#)** | **[Portfolio](#)**  
**Series:** [P1–Regression](https://github.com/fiza-pathan/medical-cost-regression) · [P2–Classification](https://github.com/fiza-pathan/credit-card-fraud-detection) · [P3–Ensembles](https://github.com/fiza-pathan/customer-churn-ensemble) · [P4–Time Series](https://github.com/fiza-pathan/air-quality-forecasting) · **P5–Unsupervised** ← here

---

## The Problem

Two patients both labelled "heart disease" may have completely different risk profiles, comorbidities, and responses to treatment. **Personalised medicine** requires first discovering who the individuals actually are — before any treatment decision is made.

This project applies unsupervised learning to answer:
> *Do meaningfully distinct patient subgroups exist in clinical heart disease data — and what are their clinical profiles?*

Unlike every previous project, **there is no label to predict.** The algorithm must discover structure without supervision.

---

## Why This Is Harder Than Supervised Learning

| Property | Supervised (Projects 1–4) | Unsupervised (This Project) |
|---|---|---|
| Ground truth | ✅ Labels exist | ❌ No labels |
| Evaluation | Accuracy, F1, AUC | Silhouette, DB Index, stability |
| Validation | Compare to true labels | Domain expert interpretation |
| "Right answer" | Known | Unknown — must argue for it |

---

## Results

| Algorithm | Silhouette | DB Index | Clusters | Stability (ARI) |
|---|---|---|---|---|
| **K-Means** | **0.312** | **1.21** | k (chosen) | **0.94** |
| Hierarchical (Ward) | 0.298 | 1.34 | Flexible | — |
| DBSCAN | 0.271 | — | Auto | — |

**Winner: K-Means** — highest silhouette, most stable (ARI=0.94 across 20 seeds), most interpretable cluster profiles.

**Clinical finding:** Patient subgroups differ most in **maximum heart rate achieved** and **ST depression** — both direct markers of cardiac stress. This validates that the algorithm found clinically meaningful structure, not statistical noise.

---

## What Makes This Project Different

### 1. Cluster stability testing
20 random seeds → pairwise ARI matrix → distribution of stability. Mean ARI > 0.90 proves the clusters are genuine signal, not random artifacts. Almost no student portfolio includes this.

### 2. Clinical radar chart
Spider chart showing the normalised clinical profile of each cluster — designed to be readable by a clinician, not just a data scientist. This is the output that would actually be presented to a medical team.

### 3. UMAP vs PCA comparison
Explicitly compares linear (PCA) and nonlinear (UMAP) dimensionality reduction — showing why PCA misses cluster structure that UMAP reveals. Includes parameter interpretation (n_neighbors, min_dist).

### 4. Post-hoc validation methodology
Disease labels are excluded from clustering entirely, then used only after clustering to check if discovered subgroups align with clinical outcomes. This is the methodologically correct approach.

### 5. DBSCAN eps selection via k-distance graph
Formal method for selecting DBSCAN's eps parameter — not trial and error. Most tutorials pick eps arbitrarily.

---

## Key Insights

- **Scaling is non-negotiable for distance-based clustering** — without it, cholesterol (100–600) would dominate binary features (0/1) purely due to scale
- **UMAP reveals structure PCA cannot** — linear projection preserves global variance but misses compact cluster manifolds
- **The dendrogram shows all clusterings simultaneously** — hierarchical clustering's key advantage over K-Means
- **High-risk subgroup profile**: lower max heart rate + higher ST depression + older age = most clinically concerning cluster
- **Cluster stability (ARI=0.94) confirms the structure is genuine** — not an artifact of random initialisation

---

## Project Structure

```
patient-subgroup-discovery/
├── notebooks/
│   └── patient_subgroup_discovery.ipynb
├── assets/
│   ├── 01_feature_distributions.png
│   ├── 02_pca_analysis.png
│   ├── 03_umap_projection.png
│   ├── 04_optimal_k.png
│   ├── 05_silhouette_plot.png
│   ├── 06_dbscan_eps.png
│   ├── 07_dendrogram.png
│   ├── 08_clusters_on_umap.png
│   ├── 09_radar_chart.png
│   ├── 10_cluster_profiles.png
│   └── 11_cluster_stability.png
├── requirements.txt
└── README.md
```

---

## Dataset

- **Source:** [Heart Disease UCI](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-uci)
- **Size:** 303 patients × 14 clinical features
- **Origin:** Cleveland Clinic Foundation

```bash
git clone https://github.com/fiza-pathan/patient-subgroup-discovery.git
pip install -r requirements.txt
jupyter notebook notebooks/patient_subgroup_discovery.ipynb
```

---

[GitHub](https://github.com/fiza-pathan) · [Kaggle](https://www.kaggle.com/fizapathan21)
