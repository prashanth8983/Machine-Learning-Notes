# Machine Learning Notes

A comprehensive collection of study materials covering core machine learning concepts from the book *Introduction to Machine Learning with Python* by Andreas Muller and Sarah Guido.

## Contents

| Chapter | Topics | Guides |
|---------|--------|--------|
| **01. Introduction** | Iris classification, scikit-learn basics | 1 |
| **02. Supervised Learning** | KNN, Linear Models, Naive Bayes, Decision Trees, Ensembles, SVM, Neural Networks, Uncertainty | 9 |
| **03. Unsupervised Learning** | Preprocessing, PCA, NMF, t-SNE, K-Means, Agglomerative Clustering, DBSCAN, Evaluation | 9 |
| **04. Feature Engineering** | Categorical Encoding, Binning & Polynomials, Feature Selection, Transformations | 5 |
| **05. Model Evaluation** | Cross-Validation, Grid Search, Metrics | 4 |
| **06. Pipelines** | Building and deploying ML pipelines | 1 |
| **07. Text Data** | Bag of Words, TF-IDF, Topic Modeling | 3 |

## Structure

Each chapter folder contains:
- **Chapter Overview Guide** (PDF) — high-level summary with diagrams and comparison tables
- **Topic subfolders**, each with:
  - A **Jupyter notebook** (`.ipynb`) with hands-on code examples and exercises
  - A **Topic Guide** (PDF) with detailed explanations, TikZ diagrams, and scikit-learn code

```
Machine Learning Notes/
├── 01. Introduction/
├── 02. Supervised Learning/
│   ├── Supervised Learning Guide.pdf
│   ├── KNN/
│   │   ├── KNN Guide.pdf
│   │   └── 01_knn.ipynb
│   ├── Linear Models/
│   ├── ...
├── 03. Unsupervised Learning/
├── 04. Feature Engineering/
├── 05. Model Evaluation/
├── 06. Pipelines/
├── 07. Text Data/
├── Machine Learning Guide.pdf          # Full 28-page comprehensive guide
└── misc/tex/                           # LaTeX source files
```

## Guides

All guides are compiled LaTeX PDFs featuring:
- **TikZ diagrams** — algorithm flowcharts, decision boundaries, bias-variance curves
- **Comparison tables** — side-by-side algorithm properties
- **Code examples** — scikit-learn implementations
- **Tips and warnings** — practical guidance boxes

The main **Machine Learning Guide.pdf** at the root is a 28-page comprehensive reference covering all topics.

## Requirements

Notebooks use Python 3 with:
- `scikit-learn`
- `numpy`
- `pandas`
- `matplotlib`
- `mglearn`

Install with:
```bash
pip install scikit-learn numpy pandas matplotlib mglearn
```

## License

For educational use. Based on content from *Introduction to Machine Learning with Python* (O'Reilly).
