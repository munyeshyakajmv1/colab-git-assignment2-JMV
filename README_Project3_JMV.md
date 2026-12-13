# Project 3 — Machine Learning for Predicting Trading Signals

**Student:** Jean Marie Vianney Munyeshyaka
**Course:** BIA | December 2026
**Data:** `historical_stock_prices.csv` — Daily Historical Stock Prices (1970–2018)

---

## Links

| Resource | Link |
|---|---|
| Notebook (Colab) | https://colab.research.google.com/drive/15Sd5VePZb0_0hl91NKtU7Fg-n97C21vs?usp=sharing |
| GitHub repository | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV |
| Notebook on GitHub | https://github.com/munyeshyakajmv1/colab-git-assignment2-JMV/blob/main/Project3_Jean_Marie_Vianney_Munyeshyaka.ipynb |

---

## What this project does

Technical indicators are computed by hand, turned into rule-based Buy / Sell / Hold signals, and then
used as the target for three families of classifiers. The workflow:

```
Historical stock data
        ↓
Technical indicators  (MACD + RSI, computed manually)
        ↓
Rule-based trading signals  (Buy / Sell / Hold)
        ↓
Machine-learning models  (Logistic Regression, Random Forest, SVM)
        ↓
Predicted signals
        ↓
Evaluation
```

No pre-built technical-analysis library is used — every formula is written out in Python and Pandas,
as the brief requires.

---

## Headline finding

The two indicators work correctly on their own, but the rule that combines them is so strict that it
nearly destroys the target.

| Stage | Buy rows | Sell rows | Hold rows |
|---|---|---|---|
| MACD alone | 1,027 | 1,027 | 23,979 |
| RSI alone | 2,798 | 3,876 | 19,359 |
| **Combined (both must agree)** | **4** | **8** | **26,016** |

Hold is 99.9539% of the target — an imbalance ratio of 6,504 to 1. On that target no model learned
anything useful: the best-performing models matched the majority-class baseline exactly by predicting
Hold for every row. The project demonstrates a complete classification workflow and reports that
result honestly rather than dressing it up.

---

## Files in this repository

| File | Description |
|---|---|
| `Project3_Jean_Marie_Vianney_Munyeshyaka.ipynb` | The notebook — code, outputs, figures and answers to every question |
| `Project3_Jean_Marie_Vianney_Munyeshyaka.pdf` | The technical report |
| `README.md` | This file |

The source dataset is not committed. It is about 1 GB unzipped and exceeds GitHub's file-size limit.

---

## How to run

1. Open the Colab link above, or upload the `.ipynb` to Colab.
2. Upload `historical_stock_prices.csv` to `/content/`. The first cell offers an upload prompt if the
   file is not already there.
3. **Runtime → Run all.** The notebook runs end to end in a few minutes.

The analysis uses the **first five tickers** after sorting by ticker and date — A, AA, AABA, AAC and
AAL, 26,033 rows. This is documented in the notebook and in the report: the full 21-million-row file
cannot be trained on in a Colab session. It is a convenience sample, not a random one, so the results
describe those five securities rather than the market.

---

## Results at a glance

| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) |
|---|---|---|---|---|
| Logistic Regression | 0.8064 | 0.3330 | 0.2690 | 0.2976 |
| Random Forest | 0.9992 | 0.4996 | 0.5000 | 0.4998 |
| SVM | 0.9990 | 0.4996 | 0.4999 | 0.4998 |
| Random Forest (tuned) | 0.9992 | 0.4996 | 0.5000 | 0.4998 |
| Random Forest (balanced, 9 rows) | 0.0145 | 0.3335 | 0.0881 | 0.0097 |

Majority-class baseline accuracy: **0.9992**.

Two further figures that matter as much as the table:

- **Predicted Buy rows:** Logistic Regression 748, Random Forest 0, SVM 0, tuned Random Forest 0.
- **Test-set class counts:** 0 Buy rows, 5,182 Hold rows, 4 Sell rows.

The test set contains no Buy rows, so every Buy metric is *undefined* rather than zero — no model can
be evaluated on a class that does not appear.

---

## Key decisions

**MACD and RSI are the target, never the features.** The signal is defined by these two indicators,
so passing them to a model as inputs would be target leakage — handing it the answer. The exclusion
is enforced by an assertion in the notebook that fails if any of those columns enters the feature
list, rather than left to a comment.

**The split is chronological, not random.** Stock data is time-based, so a random split would train
on a stock's later period and test on its earlier one. The 2015 cut left a class empty and fell back
to a quantile split at 2013-08-20. The scaler was fitted on training data only.

**The test set is left imbalanced.** It stands in for reality, and in reality Buy and Sell signals
are rare. Balancing it would flatter every model.

**Class weights rather than resampling.** Undersampling to the smallest class produced a 9-row
training set, which cannot train anything — reported as a negative result rather than presented as a
viable strategy.

---

## Notebook contents

| Part | Contents |
|---|---|
| 1 | MACD and RSI computed manually, per ticker, with crossover and threshold rules |
| 2 | Class-imbalance check, with four documented decisions |
| 3 | Feature selection with a leakage guard, and target encoding |
| 4 | Chronological split and standardization fitted on training data |
| 5 | Logistic Regression, Random Forest and SVM |
| 6 | Evaluation: per-class precision/recall/F1, macro averages, confusion matrices |
| 7 | Tuning and the balanced-sample comparison |
| 8 | Answers to the eight reflection questions |

---

## Sources

- Course Project 3 instructions, *Machine Learning for Predicting Trading Signals*.
- `historical_stock_prices.csv` (Daily Historical Stock Prices, 1970–2018).
- Evan Hallmark, *Daily Historical Stock Prices (1970–2018)*.
- Project 1 and Project 2 notebooks and reports, Jean Marie Vianney Munyeshyaka.
