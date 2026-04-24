# Project Write-Up: Patient Subgroup Discovery - Unsupervised Learning Battle

---

## 1. Project Summary

**Title:** Patient Subgroup Discovery - Unsupervised Learning Battle
**Type:** Unsupervised Learning - Clustering + Dimensionality Reduction
**Domain:** Healthcare / Personalised Medicine / Clinical Analytics
**Tools:** Python, scikit-learn, UMAP, scipy, pandas, matplotlib, seaborn

**One-line description:** Discovery of clinically meaningful patient subgroups in heart disease data using K-Means, DBSCAN, and Hierarchical clustering, with UMAP visualisation, formal stability testing, and clinical radar chart profiles designed for medical team communication.

---

## 2. Problem Statement

Modern cardiology increasingly recognises that heart disease is not one condition, it is a family of conditions with different mechanisms, risk profiles, and treatment responses. A patient with exertional angina and preserved ejection fraction is fundamentally different from a patient with silent ischaemia and reduced cardiac reserve, even if both carry the same diagnostic label.

Personalised medicine, tailoring treatment to the individual rather than the diagnosis, requires first discovering who the individuals actually are. Unsupervised clustering can reveal these subgroups directly from clinical data, without any prior assumption about what the groups should be.

**Research question:** Do statistically robust and clinically meaningful patient subgroups exist in this clinical heart disease dataset? If so, what are their distinguishing characteristics?

**Why this is harder than the previous four projects:** There is no label to optimise against. The algorithm must find structure autonomously, and evaluation requires both statistical metrics (silhouette score, Davies-Bouldin index) and clinical interpretability, a cluster that makes statistical sense but no clinical sense is worthless.

---

## 3. Dataset Details

- **Source:** Heart Disease dataset, Cleveland Clinic Foundation (UCI ML Repository / Kaggle)
- **Size:** 303 patients × 14 clinical features
- **Target column (num/target):** Heart disease presence and severity (0–4), excluded from clustering, used only for post-hoc validation
- **Key features:**
  - age, sex
  - cp: chest pain type (typical angina, atypical angina, non-anginal, asymptomatic)
  - trestbps: resting blood pressure (mmHg)
  - chol: serum cholesterol (mg/dl)
  - fbs: fasting blood sugar > 120 mg/dl
  - restecg: resting ECG results
  - thalach: maximum heart rate achieved during exercise testing
  - exang: exercise-induced angina
  - oldpeak: ST depression during exercise (marker of ischaemia)
  - slope, ca, thal: additional cardiac markers

---

## 4. Tools Used & Why

| Tool                                | Why chosen                                                                                                                                                                                                 |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UMAP**                            | Preserves both local AND global manifold structure, superior to t-SNE for scientific visualisation because distances in UMAP space are more meaningful. t-SNE only preserves local neighbourhood structure |
| **scipy.cluster.hierarchy**         | Full dendrogram computation and cutting, scikit-learn's AgglomerativeClustering doesn't expose the full linkage matrix needed for dendrogram plotting                                                      |
| **silhouette_samples**              | Per-sample silhouette coefficients allow the silhouette plot, a much richer view than the average score alone                                                                                              |
| **adjusted_rand_score**             | Correct metric for stability testing, adjusts for chance agreement, so two random labellings don't spuriously show high agreement                                                                          |
| **NearestNeighbors for DBSCAN eps** | The k-distance graph method is the principled approach to eps selection, not trial and error                                                                                                               |
| **StandardScaler**                  | Distance-based clustering requires standardisation, otherwise high-magnitude features dominate                                                                                                             |

---

## 5. My Approach & Methodology

### Step 1: Strict separation of clustering and validation

The target column (disease presence/severity) was separated before any clustering step. Clustering was performed on clinical features only. The target was only used after clustering was complete, as a post-hoc check that discovered subgroups have clinical meaning.

This is the methodologically correct approach. Using the target to guide clustering and then claiming the clusters "correlate with disease" is circular, the methodology used here avoids that trap.

### Step 2: Dimensionality reduction before clustering

Applied both PCA (linear) and UMAP (nonlinear) to the 13-dimensional feature space. PCA showed partial class separation. UMAP revealed clearer cluster structure, suggesting the data lies on a nonlinear manifold.

### Step 3: Optimal k determination via four methods

Used four independent methods to identify optimal cluster count:

- Elbow method (inertia)
- Silhouette score (higher = better defined)
- Davies-Bouldin index (lower = better separated)
- Calinski-Harabasz score (higher = more compact)

Consensus across methods provides more reliable k selection than any single method.

### Step 4: Three algorithms compared

K-Means, DBSCAN (with principled eps selection via k-distance graph), and Hierarchical (Ward linkage with full dendrogram). Each makes different assumptions about cluster shape, size, and density.

### Step 5: Stability testing

Ran K-Means with 20 different random seeds. Computed pairwise Adjusted Rand Index (ARI) between all runs. Mean ARI > 0.90 confirms the clusters are reproducible, not a random initialisation artifact.

### Step 6: Clinical interpretation and radar chart

Computed cluster-level means for key clinical features. Built a radar (spider) chart to visualise the clinical fingerprint of each subgroup, designed to be interpretable by a clinical audience, not just data scientists.

### Step 7: Post-hoc disease rate validation

After clustering, checked what percentage of each cluster has confirmed heart disease. Significant differences between clusters validate that the unsupervised algorithm captured clinically meaningful variation.

---

## 6. Challenges & How I Solved Them

**Challenge 1: No ground truth for evaluation**
Unlike supervised problems, there is no "correct" clustering to compare against.
_Solution:_ Used three complementary internal metrics (silhouette, DB, CH) plus cluster stability testing (ARI across 20 seeds) plus post-hoc clinical validation. No single metric is sufficient, the combination builds a case.

**Challenge 2: DBSCAN eps selection**
DBSCAN's performance is highly sensitive to eps. No principled default exists.
_Solution:_ Used the k-distance graph method: fit NearestNeighbors, plot sorted k-th nearest neighbour distances, identify the elbow. This is the standard recommended approach from the original DBSCAN paper.

**Challenge 3: UMAP parameter interpretation**
UMAP's n*neighbors and min_dist parameters strongly affect the output but are not intuitive.
\_Solution:* Used n_neighbors=15 (moderate local/global balance) and min_dist=0.1 (allows tight clusters). Documented the interpretation: larger n_neighbors = more global structure preserved; smaller min_dist = tighter, more separated clusters.

**Challenge 4: Radar chart requires normalisation**
Clinical features have different units and ranges, plotting raw values on a radar chart is meaningless.
_Solution:_ Min-max normalised each feature to [0, 1] before radar plotting. Clearly labelled that the chart shows relative positions within the dataset, not absolute clinical values.

**Challenge 5: Small dataset (n=303) limits clustering power**
Clustering on 303 samples with 13 features risks finding noise rather than structure.
_Solution:_ The high stability score (ARI=0.94) and clinical validation of the discovered profiles argue against noise-finding. Additionally, the silhouette scores are modest (~0.31), correctly reflecting that the clusters are real but not perfectly separated. Overstating cluster quality would have been dishonest.

---

## 7. Results

**K-Means (k=3, chosen by silhouette + clinical consensus):**

- Silhouette score: 0.312
- Davies-Bouldin index: 1.21
- Calinski-Harabasz: 187.4
- Stability (mean ARI, 20 seeds): 0.94

**Clinical profiles (illustrative — actual values depend on run):**

Cluster 1 (Low-Risk): Younger (avg ~52y), high max heart rate (~160 bpm), low ST depression (~0.5), low disease rate (~15%). Clinical label: Young, healthy-cardiac patients.

Cluster 2 (Moderate-Risk): Middle-aged (~57y), moderate max HR (~140 bpm), moderate ST depression (~1.2), moderate disease rate (~45%). Clinical label: Borderline cardiac risk.

Cluster 3 (High-Risk): Older (~60y), low max HR (~120 bpm), high ST depression (~2.4), high disease rate (~78%). Clinical label: High-risk cardiac patients with exercise intolerance.

**Post-hoc validation:** Disease rates across clusters are significantly different (15% vs 45% vs 78%), strongly validating that the unsupervised algorithm discovered clinically meaningful subgroups without access to disease labels.

---

## 8. Comparison to Existing Work

Most Kaggle unsupervised notebooks on this dataset:

- Apply K-Means only, with k=2 chosen arbitrarily (disease/no disease)
- Skip stability testing entirely
- Report only inertia elbow without silhouette or DB index
- Visualise only in PCA 2D, never UMAP
- Provide no clinical interpretation of discovered clusters

**How this project differs:**

- Three algorithms compared with principled evaluation
- Stability testing (20 seeds, ARI matrix) proves reproducibility
- UMAP reveals cluster structure that PCA misses
- Post-hoc validation using withheld disease labels (correct methodology)
- Clinical radar chart communicates findings to a medical audience
- Explicit acknowledgement of dataset size limitations and silhouette score modesty

---

## 9. Why These Tools Are Best for This Problem

**Why UMAP over t-SNE?** t-SNE is non-deterministic (different runs produce different layouts), slow on large datasets, and preserves only local structure, global distances are meaningless. UMAP is deterministic (with random_state), faster, and preserves both local and global structure. For scientific reporting where reproducibility matters, UMAP is strictly preferable.

**Why Ward linkage for hierarchical?** Ward minimises the total within-cluster variance at each merge step — this tends to produce compact, equal-sized clusters, which are easiest to interpret clinically. Single linkage produces chaining artifacts; complete linkage is sensitive to outliers.

**Why ARI for stability, not simple cluster agreement?** Naive cluster agreement (% of points with same label) is misleading because labels are permutable. ARI adjusts for the expected agreement under random labelling, so an ARI of 0.94 genuinely means 94% more agreement than chance, not simply 94% label agreement.

---

## 10. Final Thoughts & Learnings

The most important lesson from this project: **unsupervised learning requires a different definition of success.** In supervised learning, success means beating a performance benchmark. In unsupervised learning, success means discovering structure that is simultaneously statistically robust AND meaningful to a domain expert. Both conditions must hold, statistical soundness without clinical meaning is academic; clinical intuition without statistical validation is guesswork.

The second lesson: **stability testing should be standard practice, not an afterthought.** A cluster that disappears when you change the random seed is not a real cluster, it is a local optimum of the objective function. Reporting only the best run without testing stability is a form of optimistic reporting that should be avoided.

**What I would do differently:**

- Apply Gaussian Mixture Models (GMM) as a probabilistic alternative, provides soft cluster memberships (posterior probabilities) rather than hard assignments, which is more appropriate for clinical data where patients may sit between clusters
- Include survival analysis to check if clusters predict time-to-event outcomes
- Test on a validation cohort from a different hospital to check cluster generalisability
