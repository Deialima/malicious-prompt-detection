# 🛡️ Malicious Prompt Detection (Jailbreak / Prompt Injection)

**TripleTen Data Science Final Project — approved.**

A detection system that flags malicious prompts — jailbreak and prompt-injection attempts — before they reach generative AI infrastructure, plus a multiclass classifier that identifies the attack type.

## 📌 Project Overview

Keyword-based moderation misses most attacks and is easy to evade with obfuscation. This project builds and rigorously evaluates ML classifiers for two tasks:

1. **Binary detection** — is this prompt malicious or benign?
2. **Attack-type classification** — among malicious prompts, which of 5 attack categories is it (direct injection, jailbreak/persona, obfuscation, extraction, indirect/contextual)?

## 📁 Data

- ~6,270 prompts (train 4,391 / validation 941 / test 942), ~59% malicious in the cleaned training set
- Leakage cleanup between partitions: 66 internal duplicates and 57 texts that also appeared in validation/test were removed from training (final train: 4,268 rows)

## 🛠️ Approach

- **Features:** word TF-IDF (1–2 grams, 5,000 features) + character TF-IDF (`char_wb`, 3–5 grams, 3,000 features — captures obfuscation such as base64 or symbol substitution) + text-length attributes
- **Models compared:** Logistic Regression, Random Forest, Linear SVM — `class_weight='balanced'`, hyperparameters tuned with `GridSearchCV` + 5-fold `StratifiedKFold`
- **Baselines:** most-frequent class, stratified dummy, and a keyword-rule moderator (the status quo)

## 📈 Results (held-out test set)

| Task | Model | Headline metrics |
|---|---|---|
| Binary detection | Random Forest | **F1 0.961 · Recall 0.973 · AUC-ROC 0.993 · False-positive rate 0.074** |
| Attack type (5 classes) | Logistic Regression | **F1-macro 0.814** |

All KPI thresholds defined in the project plan were met on the test set. The keyword-rule baseline, by contrast, caught only a small fraction of attacks.

## 🔍 Error Analysis & Limitations

Segmenting performance by data source revealed **shortcut learning / source bias**: accuracy is ~99–100% on the best-represented sources but drops to ~44–63% on underrepresented ones. The aggregate metrics therefore overstate performance on unseen prompt styles. The notebook also calibrates the decision threshold for a production false-positive budget (FPR ≤ 5% on validation) and recommends human review plus collecting real product prompts before deployment.

## 🧰 Technologies

Python · pandas · scikit-learn · TF-IDF · Jupyter Notebook

## 👩‍💻 Author

**Andreia Medeiros Lima** — [GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-m-lima)

---

## Reproducibility

- **Environment:** Python 3.11+ with Jupyter Notebook.
- **Install dependencies:** `pip install pandas numpy scikit-learn matplotlib jupyter`.
- **Data access:** the prompt dataset (~6,270 prompts, pre-split into train 4,391 / validation 941 / test 942) was provided by TripleTen for the final project and is not redistributed in this repository. The notebook loads it from the `/datasets/` directory; obtain the files through TripleTen and place them there, or update the paths in the notebook's data-loading cells.
- **Execution sequence:** open `Projeto_Final.ipynb` and run the cells top to bottom — load the partitions, remove leakage (internal duplicates and texts shared with validation/test), build word + character TF-IDF features with text-length attributes, compare baselines and models (Logistic Regression, Random Forest, Linear SVM) with `GridSearchCV` and 5-fold `StratifiedKFold`, evaluate on the held-out test set, and segment performance by data source (source-bias analysis).
- **Expected headline results:** binary detection with Random Forest reaches test F1 0.961, recall 0.973, AUC-ROC 0.993, and false-positive rate 0.074; attack-type classification (5 classes) with Logistic Regression reaches F1-macro 0.814. Accuracy drops to ~44–63% on underrepresented data sources (source bias), so aggregate metrics overstate performance on unseen prompt styles.
