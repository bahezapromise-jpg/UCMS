# Portfolio Project 2 – Part 1: UCMS intent classifier

Intent classifier for the Umuseke Choir Management System (UCMS) chatbot (Portfolio Project 1), compared with the chatbot's own keyword rules.

## Files
- `intents.csv` – improved Assignment 8 dataset: 240 sentences, 8 intents, 30 per intent, fixed `train` (192) / `test` (48) split.
- `Portfolio_Project_2_Part_1_Classifier.ipynb` – training, rule reproduction, comparison and conclusions (run top to bottom).
- `intent_classifier.joblib` – trained model (TF-IDF word + character n-grams, logistic regression).

## Result (48 test sentences)
| System | Accuracy | Macro-F1 |
|---|---|---|
| Chatbot rules (`handleAskAi` in `index.html`) | 8.3% | 0.12 |
| Classifier | 81.2% | 0.82 |

The rules cover only 3 of the 8 intents and miss 14 of the 18 test sentences belonging to those 3, because they need exact keywords. See the notebook for the full analysis and limits.

## Run
```bash
pip install scikit-learn pandas matplotlib joblib
jupyter notebook Portfolio_Project_2_Part_1_Classifier.ipynb
```
