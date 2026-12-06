# Code Smell Detection with Ensemble Learning (WEKA)

Code smells are signs of poor design that make software hard to maintain. This project reviews a published study on detecting them automatically with ensemble machine learning, then **re-runs the approach in WEKA** on a real *God Class* dataset and compares our results with the paper.

**Course:** IS446 Knowledge Discovery and Data Mining — Prince Sultan University (Fall 2026)
**Team:** Reema Alnamazi · Haya Alqahtani · Leena Alarifi · Lara AlKahtani

---

## What we did

1. **Paper review** — *Code Smell Detection Using Ensemble Machine Learning Algorithms* (Dewangan et al., 2022): datasets, Min-Max normalization, SMOTE, Chi-square feature selection, 7 algorithms, 10-fold cross-validation.
2. **Data preparation in WEKA** — God Class dataset (287 instances, 61 software metrics); removed 4 text attributes.
3. **Feature selection** — Chi-square ranking, keeping the top **12** metrics.
4. **Class balancing** — SMOTE applied inside a `FilteredClassifier` / `MultiFilter`, so balancing happens only on training folds.
5. **Ensemble models** — Voting and LogitBoost, evaluated with stratified 10-fold cross-validation.

## Results

| Configuration | Accuracy |
|---|---|
| **Voting ensemble** | **82.58%** (237 / 287 correct) |
| LogitBoost + SMOTE | 81.88% |
| LogitBoost + Chi-square (12 metrics) + SMOTE | 81.88% |

- Voting was the best of our configurations.
- Cutting the features from **61 to 12** with Chi-square kept LogitBoost's accuracy unchanged, so a much simpler model performs just as well.
- Our accuracy is lower than the paper's 97.62% on God Class; the datasets and model settings differ, so this is a partial replication, not an exact one.

## Tools

WEKA · Chi-square attribute evaluation · SMOTE · FilteredClassifier · Vote · LogitBoost

## Files

- `Project_Report.pdf` — paper summary, WEKA screenshots of every step, comparison table and conclusion

## References

- Dewangan, S., Rao, R. S., Mishra, A., & Gupta, M. (2022). Code smell detection using ensemble machine learning algorithms. *Applied Sciences, 12*(20), 10321. https://doi.org/10.3390/app122010321
- Pereira dos Reis, J., Brito e Abreu, F., & Figueiredo Carneiro, G. (2022). *Code smells dataset (oracles)*. Zenodo. https://doi.org/10.5281/zenodo.6555241
