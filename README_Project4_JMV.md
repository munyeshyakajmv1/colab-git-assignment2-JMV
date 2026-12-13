# Project 4 — Unsupervised Image Clustering and Visualization

**Student:** Jean Marie Vianney Munyeshyaka
**Course:** BIA | December 2026
**Dataset:** MNIST handwritten digits, loaded through `sklearn.datasets.fetch_openml("mnist_784")`

---

## Links

| Resource | Link |
|---|---|
| Notebook (Colab) | https://colab.research.google.com/drive/1lA4CIDF-Y03zWxVWmvQlC6EcVwDnhQrP?usp=sharing |
| GitHub repository | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV |
| Notebook on GitHub | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV/blob/main/Project4_Jean_Marie_Vianney_Munyeshyaka.ipynb |

---

## The question this project asks

> Can K-Means clustering discover meaningful groups of similar handwritten digits **without being
> told which digit each image represents**?

That last clause is the whole point. K-Means sees 784 numbers per image and groups them by
similarity on its own. The true digit labels exist in the dataset and are used **only afterwards**,
to interpret what the algorithm found. They are never passed to K-Means.

```
Data without target  →  K-Means  →  Groups
```

## How this differs from Project 3

| | Project 3 | Project 4 |
|---|---|---|
| Learning type | Supervised | Unsupervised |
| Input | Features + a known target | Features only |
| The algorithm is told the answer | Yes | **No** |
| Output | Predicted Buy / Sell / Hold | Cluster numbers |
| Labels used when | During training | Only afterwards, to interpret |

---

## Headline finding

K-Means recovered about **half** the digit structure with no labels at all.

- **Five of ten clusters are dominated by one digit at 70% or more purity** — mean purity 64.8%.
- The groups **held their character on 10,000 unseen images**: the training and holdout digit-mix
  tables are nearly identical (cluster 1 goes 88.0% → 89.0% digit 2; cluster 6 goes 89.3% → 86.1%
  digit 0).
- The other five clusters are mixed, and **cluster 4 is a statistical tie** — 34.1% digit 9 against
  33.9% digit 4.

The failures are not random. **Merging** happened between digits that look alike (9 with 4, 7 with 9,
8 with 5) and **splitting** happened within digits written inconsistently (digit 5 keeps only 33.1%
of its images in any one cluster).

---

## Results at a glance

| Measure | Value |
|---|---|
| Images clustered | 10,000 (of 70,000) |
| Features per image | 784 (28 × 28, flattened) |
| K chosen | 10 |
| Final inertia | 390,343.06 |
| Cluster size range | 513 to 1,487 (2.90×) |
| Clusters with one dominant digit (≥70%) | 5 of 10 |
| Mean cluster purity | 64.8% |
| Most coherent cluster | 7 (silhouette 0.2199) |
| Least coherent cluster | 3 (silhouette 0.0078) |
| PCA variance retained (2 components) | 16.94% |
| Holdout mean concentration | 58.4% |

---

## Files in this repository

| File | Description |
|---|---|
| `Project4_Jean_Marie_Vianney_Munyeshyaka.ipynb` | The notebook — code, outputs, figures and answers to every question |
| `Project4_Jean_Marie_Vianney_Munyeshyaka.pdf` | The technical report |
| `README.md` | This file |

The MNIST dataset is loaded through scikit-learn at runtime and is not committed.

---

## How to run

1. Open the Colab link above, or upload the `.ipynb` to Colab.
2. **Runtime → Run all.** The notebook downloads MNIST through `fetch_openml`, so it needs a network
   connection on the first run. It completes in a few minutes.

The analysis uses a **fixed-seed random sample of 10,000 images**, as the brief specifies, so anyone
running it gets identical clusters.

---

## Notebook contents

| Part | Contents |
|---|---|
| 1 | Load MNIST, check shape and range, view sample images, normalize to 0–1 |
| 2 | Elbow method, final K-Means model, cluster sizes |
| 3 | Cluster centroids and the images inside each cluster, with a coherence check |
| 4 | Crosstab of clusters against the true digits, purity and split analysis |
| 5 | PCA to two dimensions, coloured by cluster and by true digit |
| 6 | Predicting clusters for unseen images, validated on 10,000 holdout images |
| 7 | Answers to the eight final-analysis questions |
| 8 | Optional extension: t-SNE compared against PCA |

---

## Key decisions

**`y` is never passed to K-Means.** The digit labels are carried alongside the sample for
interpretation only. If they influenced the clustering, the question would answer itself.

**Normalization by 255, not standardization.** Dividing every pixel by its own standard deviation
would amplify near-constant background pixels into high-variance features and give them weight they
do not deserve. Dividing by the constant 255 preserves each pixel's relative importance. This
matters because 80.86% of all pixels are exactly black.

**K = 10 from the elbow plus domain judgement.** Inertia falls from 432,528 at K = 5 to 390,343 at
K = 10 to 365,525 at K = 15, so the first five extra clusters earn roughly twice what the next five
do. The curve is not perfectly flat — K = 9 to 10 buys only 6,077 — so the elbow alone could not
settle it; MNIST containing ten digits supports the choice, and Part 4 tests it rather than assuming
it.

**The PCA variance figure is reported, not hidden.** Two components retain only 16.94% of the
structure, so the scatter cannot settle whether the clustering is good. The t-SNE comparison
confirms this: the same images separate far more clearly under a method that preserves local
neighbourhoods.

---

## Sources

- Course Project 4 instructions, *Unsupervised Image Clustering and Visualization*.
- MNIST handwritten digits (LeCun et al.), loaded through `sklearn.datasets.fetch_openml("mnist_784")`.
- Scikit-learn documentation for `KMeans`, `PCA` and `TSNE`.
- Project 3 notebook and report, Jean Marie Vianney Munyeshyaka.
