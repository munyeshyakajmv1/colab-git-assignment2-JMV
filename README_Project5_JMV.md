# Project 5 — Basic Natural Language Processing with Unsupervised Learning

**Student:** Jean Marie Vianney Munyeshyaka
**Course:** BIA | December 2026
**Dataset:** 20 Newsgroups, loaded through `sklearn.datasets.fetch_20newsgroups`

---

## Links

| Resource | Link |
|---|---|
| Notebook (Colab) | https://colab.research.google.com/drive/1ndT3sv-KtDaGQx0y9TraXvclg80uWepG?usp=sharing |
| GitHub repository | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV |
| Notebook on GitHub | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV/blob/main/Project5_Jean_Marie_Vianney_Munyeshyaka.ipynb |

---

## The question this project asks

> Can we group documents by topic, without telling the algorithm what the topics are?

Across the first four projects the data was numbers, then pixels. Now it is text — and text cannot be
clustered directly. K-Means measures distance, and there is no distance between two sentences. The
workflow is therefore a sequence of conversions:

```
Raw text (unreadable to K-Means)
        ↓
TF-IDF vectors (numbers, one per document)
        ↓
K-Means (groups by distance)
        ↓
Clusters (no topic labels attached)
        ↓
Interpretation (a human reads the words and names the topics)
```

**K-Means is never given the newsgroup labels.** The 20 categories exist in the dataset and are used
only at the end, to check what the algorithm found.

---

## Headline finding

K-Means found **four coherent topics and one large residual cluster**.

| Cluster | Documents | Topic | Largest newsgroup | Share |
|---|---|---|---|---|
| 0 | 1,251 | Professional sport | `rec.sport.hockey` | 57.0% |
| 1 | 1,187 | PC and Mac hardware | `comp.sys.ibm.pc.hardware` | 38.3% |
| 2 | 2,870 | Computing software | `comp.windows.x` | 23.8% |
| 3 | **9,784** | **Not a topic — residual** | `rec.motorcycles` | **9.2%** |
| 4 | 3,754 | Religion and politics | `soc.religion.christian` | 19.1% |

**Cluster 3 holds 52% of the corpus and is five times the smallest cluster.** Its centroid terms are
`just, like, don, know, think, good` — ordinary conversational English — and no newsgroup holds more
than a tenth of it. That is the characteristic failure mode for text clustering: when a group of
documents shares only ordinary vocabulary, K-Means has no distinctive signal to separate them by, so
they collect at the centre of the space rather than distributing across topics.

---

## Results at a glance

| Measure | Value |
|---|---|
| Documents | 18,846 across 20 categories |
| Token reduction after cleaning | 24.0% (3,423,145 → 2,600,504) |
| Documents left with zero tokens | 539 (2.9%) |
| TF-IDF features | 20,000 |
| Matrix sparsity | 99.74% empty |
| K used | 5 |
| Cluster size range | 1,187 to 9,784 (8×) |
| Mean top-newsgroup share | 29.5% |
| Holdout agreement | 54.8% |
| Holdout silhouette | 0.0010 |
| PCA variance retained (2 components) | 0.76% |

---

## Files in this repository

| File | Description |
|---|---|
| `Project5_Jean_Marie_Vianney_Munyeshyaka.ipynb` | The notebook — code, outputs, figures and answers to every question |
| `Project5_Jean_Marie_Vianney_Munyeshyaka.pdf` | The technical report |
| `README.md` | This file |

The 20 Newsgroups dataset downloads through scikit-learn at runtime and is not committed.

---

## How to run

1. Open the Colab link above, or upload the `.ipynb` to Colab.
2. **Runtime → Run all.** The first cell downloads the 20 Newsgroups dataset, so it needs a network
   connection on the first run. It completes in a few minutes.

---

## Notebook contents

| Part | Contents |
|---|---|
| 1 | Load the dataset, explore categories and document lengths, read example posts |
| 2 | Preprocessing (lowercase, punctuation, tokenization, stopwords) and TF-IDF |
| 3 | K-Means at K = 5, with the elbow curve computed alongside |
| 4 | Cluster interpretation from centroid terms, distinctive terms and actual documents |
| 5 | PCA to two dimensions, coloured by cluster and by true subject area |
| 6 | Applying the model to unseen documents, with cohesion, separation and silhouette |
| 7 | Final analysis — the seven questions |

---

## Key decisions

**Headers, footers and quotes were removed.** This is the single most consequential choice in the
notebook. Those fields correlate almost perfectly with the newsgroup — posts to a group come from the
same organisations — so leaving them in would let the clustering "succeed" by separating email
domains rather than subject matter. Removing them makes the task harder and the result meaningful.

**TF-IDF rather than a raw word count.** A word count would rank "the" as the most important word in
most documents and let document length drive distance. TF-IDF gives a word weight when it is frequent
in one document but rare overall, which is what identifies a topic. The results show the mechanism
directly: cluster 3's centroid terms are ordinary connectives while its distinctive terms are
`convertible, rust, miata, corvette`.

**The holdout was transformed, not re-fitted.** Calling `fit_transform` on the new documents would
build a different vocabulary and a different IDF, so the new vectors would live in a different space
from the centroids and the distances would be meaningless. The holdout uses `transform` — applying
what was already learned.

**K = 5 is an operational choice, not an optimum.** The elbow curve falls smoothly with no bend, and
with 20 categories in the data five clusters cannot recover them. The report states this rather than
presenting five clusters as five topics.

---

## Limitations carried forward

K-Means assumes clusters are distinct and roughly spherical, and text is neither — a document can be
about several topics at once, but K-Means places each one in exactly one cluster. It also measures
similarity as Euclidean distance between TF-IDF vectors, which treats words as independent: `car` and
`automobile` are as unrelated as `car` and `orbit`. That is what word embeddings address. And the
500-word vocabulary left `edu` and `com` among cluster 3's top terms — domain fragments that signature
removal does not catch.

---

## Sources

- Course Project 5 instructions, *Basic Natural Language Processing with Unsupervised Learning*.
- 20 Newsgroups dataset, loaded through `sklearn.datasets.fetch_20newsgroups`.
- Scikit-learn documentation for `TfidfVectorizer`, `CountVectorizer`, `KMeans` and `PCA`.
- Project 4 notebook and report, Jean Marie Vianney Munyeshyaka.
