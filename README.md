# Eigenarium — Interactive Machine Learning Laboratory

**Course:** MATH 461 — Fundamentals of Machine Learning (BS Mathematics, Semester VII)  
**Institution:** Centre for Advanced Studies in Pure and Applied Mathematics (CASPAM), Bahauddin Zakariya University, Multan  
**Student:** Muhammad Danish (Roll No. `BSM-23-16`) · **Instructor:** Prof. Dr. Imran Javaid  
**Repository:** https://github.com/danishcorder/Eigenarium

---

## Overview

Eigenarium is a zero-backend, client-side educational machine learning laboratory written in vanilla HTML, CSS, JavaScript, Canvas 2D, and SVG. Every model, matrix decomposition, optimizer, data profiler, and interactive laboratory runs deterministically in the browser so learners can test hypotheses, inspect fitted parameters and source code, compare generalization gaps, and validate metrics directly.

## 100-Mark CASPAM Rubric Coverage Map

| # | Criterion | Marks | Where Demonstrated in Eigenarium |
|---:|---|---:|---|
| 1 | Course content & conceptual understanding | 10 | **20 Topics (`#topics`)** & **ML Academy (`#academy`)** covering 7 structured learning paths from foundations to gradient boosting and face detection. |
| 2 | Mathematical foundations | 15 | **Mathematics & Theory (`#math`)**, **PCA Interactive Lab (`#pca`)** with step-by-step covariance/eigenvector derivations, and **ML Arena (`#arena`)** live fitted equations. |
| 3 | Data understanding & preprocessing | 10 | **Data Lab (`#data`)** with CSV onboarding, mean/median imputation, standard/min-max scaling, train-vs-full scaling leakage check, IQR outlier detection, Pearson correlation matrix, and HTML table extractor. |
| 4 | Machine learning implementation | 10 | **From-scratch JavaScript implementations** (k-NN, Regularised Logistic Regression, Gaussian Naive Bayes, CART Decision Tree, Random Forest, Pegasos RBF-SVM, Ridge regression, Jacobi PCA, Isomap, LLE, k-Means++, HOG face detector, 2-5-5-1 SGD MLP, and binned Gradient Boosting), inspectable live inside the ML Arena. |
| 5 | Interactive ML laboratories | 10 | **Labs Hub (`#labs`)** and **20 Topic Labs** featuring real-time sliders, pin-as-baseline comparison tables, and 16 curated what-if scenarios. |
| 6 | Visualization & animation | 10 | **2D/3D ML Arena decision surfaces**, **3D Lab (`#lab3d`)** (neural pass, gradient descent landscape, 3D k-means), **Hero live SGD MLP**, **Stepwise PCA visualizer**, and **SVG/Canvas animations**. |
| 7 | Model evaluation & scientific validation | 10 | **Validation Studio (`#arena/validation-lab`)** with 70/30 held-out splits, overfitting gap flags, ROC & PR curves, threshold-aware confusion matrices, permutation feature importance, learning curves, and CSV split export. |
| 8 | What-if analysis & model comparison | 5 | **Multi-model Arena Leaderboard**, 20-seed stability sweep, **What-If Playground (`#labs/whatif`)**, and **Real-Data 5-Fold Comparison Workbench (`#resources/compare`)**. |
| 9 | Real-world applications & decision support | 5 | **Semester Project (`#project`)** (FMCG 7-day stockout risk with chronological split, 7-day embargo, and live LR/RF/HistGB fitting), **Model Use-Case Studio (`#artifacts/ucs`)**, **Applications (`#projects`)**, and **Future Ventures (`#future-ventures`)**. |
| 10 | Website design & user experience | 5 | Responsive light/dark theme UI, accessible keyboard-navigable controls and canvases, reduced-motion support, skip links, and fast client-side routing. |
| 11 | Originality & innovation | 5 | Live zero-dependency browser ML engine combining inspectable mathematical derivations, from-scratch JS source inspection, 3D probability/loss surfaces, and cost-sensitive threshold tooling. |
| 12 | Documentation, presentation & viva | 5 | **Methodology (`#method`)**, **About & Evidence (`#about`)** with viva defense guide and transparent AI-assistance disclosure, **Python/scikit-learn companion examples (`#resources/python`)**, and this `README.md`. |

## Implemented Algorithms (From Scratch in Browser)

- **Supervised Classification (`#arena`, `#resources/compare`, `#project`)**: k-Nearest Neighbours, L2-regularised Logistic Regression (with optional quadratic feature map), Gaussian Naive Bayes, CART Decision Tree (Gini/entropy impurity), Random Forest (bootstrap + random feature subset), Pegasos SVM (Random Fourier Features for RBF approximation & dual SMO in topic labs), and Histogram-Binned Gradient Boosted Trees (residual trees in the Semester Project Explorer).
- **Regression & Optimization (`#academy`, `#artifacts/dia`)**: Closed-form Ridge regression via Gaussian elimination normal equations; gradient descent stability analysis on ill-conditioned quadratics.
- **Unsupervised Learning (`#pca`, `#artifacts/seg`, `#artifacts/dim`, `#lab3d`)**: Jacobi symmetric eigendecomposition for PCA, k-means++ multi-start clustering, Isomap (k-NN graph + Floyd–Warshall shortest paths + classical MDS), and Locally Linear Embedding (LLE).
- **Computer Vision (`#topics/face`)**: Histogram of Oriented Gradients (HOG, 5×5 cells × 8 bins) + sliding-window logistic detector + Intersection-over-Union Non-Maximum Suppression on LFW face/non-face patches.

## Embedded Public Datasets (`data.json`)

All real-world benchmarks are exported from `scikit-learn` and `scikit-image` into `data.json`:

- **Iris** (`150 × 4`, 3 classes, UCI CC BY 4.0)
- **Wine** (`178 × 13`, 3 cultivars, UCI CC BY 4.0)
- **Breast Cancer Wisconsin Diagnostic** (`569 × 30`, 2 classes recoded with `1 = malignant`, UCI CC BY 4.0)
- **Diabetes** (`442 × 10`, continuous target, LARS / Efron et al. 2004)
- **LFW Face Subset** (`200` grey `25×25` patches: 100 faces, 100 non-faces, `scikit-image`)

## Running Locally

Because browsers restrict `fetch("./data.json")` over `file://`, serve the directory over HTTP:

```bash
cd Eigenarium
python3 -m http.server 8000
# Open http://localhost:8000
```

## Scientific Integrity & Limitations

- Seeded synthetic experiments (ML Arena, PCA Explorer, Monte Carlo risk simulator, and FMCG 100-SKU teaching dataset) are educational demonstrations and not production telemetry or evidence of commercial ROI.
- All preprocessing statistics (imputation, scaling, PCA projections) used in model evaluations (`#arena`, `#resources/compare`, `#project`) are fitted strictly on training folds to prevent data leakage.
- Pegasos RBF-SVM outputs are passed through a squashing logistic function for ranking/ROC-AUC comparisons rather than calibrated Platt probabilities.
