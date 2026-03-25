<div align="center">

<!-- ═══════════════════════════════════════════════════════════ -->
<!--            WARM GOLD ACADEMIC BANNER                       -->
<!-- ═══════════════════════════════════════════════════════════ -->

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:1a0a00,30:3d1f00,60:7c4a00,100:c8860a&height=220&section=header&text=Supervised%20Learning&fontSize=62&fontColor=ffd700&fontAlignY=45&desc=Teaching%20Machines%20from%20Labeled%20Experience&descSize=17&descColor=f5c842&descAlignY=66&animation=twinkling&stroke=c8860a&strokeWidth=1" width="100%"/>

<br/>

<!-- Gold shimmer typing animation -->
<img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&weight=700&size=26&pause=1200&color=F5C842&background=1A0A0000&center=true&vCenter=true&width=750&lines=📐+Learn+from+Labeled+Data;🎯+Predict+%7C+Classify+%7C+Regress;🏆+Algorithms+that+Generalize;✨+From+Training+to+Production" alt="Typing SVG"/>

<br/><br/>

<!-- Badge row — warm amber palette -->
![Python](https://img.shields.io/badge/Python-3.10+-f5c842?style=flat-square&logo=python&logoColor=1a0a00&labelColor=3d1f00)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-f5c842?style=flat-square&logo=scikitlearn&logoColor=1a0a00&labelColor=3d1f00)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-f5c842?style=flat-square&logo=tensorflow&logoColor=1a0a00&labelColor=3d1f00)
![License](https://img.shields.io/badge/License-MIT-f5c842?style=flat-square&labelColor=3d1f00)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-f5c842?style=flat-square&labelColor=3d1f00)

<br/>

<!-- Animated skill progress bars -->
<img src="https://skillicons.dev/icons?i=python,tensorflow,pytorch,sklearn,numpy,pandas,matplotlib,jupyter&theme=dark" />

</div>

---

## ✦ What is Supervised Learning?

<img align="right" src="https://readme-typing-svg.demolab.com?font=Courier+Prime&size=12&pause=9999&color=F5C842&background=1A0A0000&width=280&height=120&lines=INPUT+→+[MODEL]+→+OUTPUT%0ALabels+guide+the+learning%0AMinimize+Loss+→+Generalize" alt="formula"/>

> **Supervised Learning** is a branch of Machine Learning where an algorithm learns a mapping function **f(X) → Y** from a **labeled training dataset** — pairs of inputs **X** and known outputs **Y**. The model is trained to minimize the difference between its predictions and the true labels, then generalizes to unseen data.

The word *"supervised"* comes from the idea of a **teacher** providing the correct answers during training. The algorithm adjusts itself until its predictions align with those answers.

**Two core problem types:**

```
 Classification                   Regression
 ─────────────────                ─────────────────────
 X → discrete class               X → continuous value
 "Is this email spam?"            "What will the price be?"
 "Cat or Dog?"                    "How many units will sell?"
 Output: {0, 1, 2 ...}           Output: ℝ (any real number)
```

---

## ✦ The Learning Pipeline

<div align="center">

```mermaid
flowchart LR
    A([🗂 Labeled\nDataset]) -->|Split| B([✂ Train / Val\n/ Test])
    B --> C([🔧 Feature\nEngineering])
    C --> D([🧠 Choose\nAlgorithm])
    D --> E([⚙ Train\nModel])
    E --> F([📉 Compute\nLoss])
    F -->|Gradient| G([🔄 Update\nWeights])
    G --> E
    E --> H([📊 Evaluate\nMetrics])
    H --> I{Good\nEnough?}
    I -- No --> J([🔩 Tune\nHyperparams])
    J --> D
    I -- Yes --> K([🚀 Deploy])

    style A fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style B fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style C fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style D fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style E fill:#5a2d00,color:#ffd700,stroke:#ffd700,stroke-width:2px
    style F fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style G fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style H fill:#3d1f00,color:#f5c842,stroke:#c8860a,stroke-width:2px
    style I fill:#7c4a00,color:#ffd700,stroke:#ffd700,stroke-width:3px
    style J fill:#4a1500,color:#ff9955,stroke:#ff7722,stroke-width:2px
    style K fill:#1a3a00,color:#88ff66,stroke:#44cc22,stroke-width:2px
```

</div>

---

## ✦ Core Algorithms

<div align="center">

<!-- Animated twinkling skill-tier table -->

| Algorithm | Type | Best For | Complexity |
|-----------|------|----------|------------|
| 📏 **Linear Regression** | Regression | Continuous output, linear relationships | ⭐ |
| 🔰 **Logistic Regression** | Classification | Binary & multiclass, probabilistic output | ⭐ |
| 🌳 **Decision Tree** | Both | Interpretable rules, non-linear data | ⭐⭐ |
| 🌲 **Random Forest** | Both | High accuracy, feature importance | ⭐⭐⭐ |
| ⚡ **Gradient Boosting (XGBoost)** | Both | Tabular data champion, Kaggle winner | ⭐⭐⭐ |
| 📍 **K-Nearest Neighbors** | Both | Simple baseline, instance-based | ⭐⭐ |
| 🧭 **Support Vector Machine** | Both | High-dimensional, margin maximization | ⭐⭐⭐ |
| 🧠 **Neural Network (DNN)** | Both | Complex patterns, large datasets | ⭐⭐⭐⭐⭐ |
| 📈 **Naive Bayes** | Classification | Text classification, NLP | ⭐ |

</div>

---

## ✦ Step-by-Step Breakdown

### 1. Data Collection & Splitting

<img src="https://img.shields.io/badge/PHASE_01-DATA-f5c842?style=flat-square&labelColor=3d1f00&logo=databricks&logoColor=f5c842"/>

Collect labeled examples (X, y) and divide them into three non-overlapping sets:

```python
from sklearn.model_selection import train_test_split

# 70% train | 15% validation | 15% test — stratified for classification
X_temp, X_test, y_temp, y_test = train_test_split(
    X, y, test_size=0.15, random_state=42, stratify=y)

X_train, X_val, y_train, y_val = train_test_split(
    X_temp, y_temp, test_size=0.15, random_state=42, stratify=y_temp)

print(f"Train: {X_train.shape} | Val: {X_val.shape} | Test: {X_test.shape}")
```

| Set | Purpose | Typical Size |
|-----|---------|-------------|
| **Train** | Model learns weights from this | 70% |
| **Validation** | Tune hyperparameters, early stopping | 15% |
| **Test** | Final unbiased performance estimate | 15% |

> ⚠️ **Golden Rule:** Never touch the test set until final evaluation.

---

### 2. Feature Engineering

<img src="https://img.shields.io/badge/PHASE_02-FEATURES-f5c842?style=flat-square&labelColor=3d1f00&logo=apachespark&logoColor=f5c842"/>

Transform raw data into informative representations:

```python
import numpy as np
import pandas as pd
from sklearn.preprocessing import StandardScaler, LabelEncoder

# Scaling — critical for distance-based models & neural networks
scaler  = StandardScaler()
X_train = scaler.fit_transform(X_train)   # fit ONLY on train!
X_val   = scaler.transform(X_val)
X_test  = scaler.transform(X_test)

# Interaction features
df["age_income"]    = df["age"] * df["income"]
df["income_sq"]     = df["income"] ** 2

# One-hot encode categoricals
df = pd.get_dummies(df, columns=["city","category"], drop_first=False)
```

**Common Transformations:**
- 🔢 Normalization / Standardization
- 🏷️ Label & One-Hot Encoding
- 📐 Polynomial & Interaction features
- 🪣 Binning continuous variables
- 🔍 PCA / dimensionality reduction

---

### 3. Model Selection & Training

<img src="https://img.shields.io/badge/PHASE_03-TRAINING-f5c842?style=flat-square&labelColor=3d1f00&logo=tensorflow&logoColor=f5c842"/>

```python
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.svm import SVC
import xgboost as xgb

# Option A — Random Forest
rf = RandomForestClassifier(n_estimators=300, max_depth=10,
                             random_state=42, n_jobs=-1)
rf.fit(X_train, y_train)

# Option B — XGBoost (state-of-the-art for tabular)
xgb_model = xgb.XGBClassifier(
    n_estimators=500, learning_rate=0.05,
    max_depth=6, subsample=0.8,
    colsample_bytree=0.8, use_label_encoder=False,
    eval_metric="logloss", random_state=42
)
xgb_model.fit(X_train, y_train,
              eval_set=[(X_val, y_val)],
              early_stopping_rounds=30,
              verbose=False)

# Option C — Deep Neural Network
import tensorflow as tf
model = tf.keras.Sequential([
    tf.keras.layers.Dense(256, activation="relu", input_shape=(X_train.shape[1],)),
    tf.keras.layers.BatchNormalization(),
    tf.keras.layers.Dropout(0.3),
    tf.keras.layers.Dense(128, activation="relu"),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(1, activation="sigmoid"),   # binary
])
model.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"])
model.fit(X_train, y_train, validation_data=(X_val, y_val),
          epochs=100, batch_size=32,
          callbacks=[tf.keras.callbacks.EarlyStopping(patience=10)])
```

---

### 4. Loss Functions

<img src="https://img.shields.io/badge/PHASE_04-LOSS-f5c842?style=flat-square&labelColor=3d1f00&logo=pytorch&logoColor=f5c842"/>

The loss function measures how wrong the model is. Training minimizes it.

```
Classification:
  Binary Cross-Entropy  = -[y·log(ŷ) + (1-y)·log(1-ŷ)]
  Categorical CE        = -Σ yᵢ · log(ŷᵢ)
  Focal Loss            = -αₜ(1-pₜ)ᵞ log(pₜ)   ← imbalanced datasets

Regression:
  MSE   = (1/n) Σ (y - ŷ)²          ← penalizes large errors heavily
  MAE   = (1/n) Σ |y - ŷ|           ← robust to outliers
  Huber = blend of MSE + MAE         ← best of both worlds
```

| Problem | Recommended Loss |
|---------|-----------------|
| Binary Classification | Binary Cross-Entropy |
| Multi-class | Categorical Cross-Entropy |
| Regression | MSE (normal) / MAE (outliers) |
| Imbalanced | Focal Loss |

---

### 5. Evaluation Metrics

<img src="https://img.shields.io/badge/PHASE_05-EVALUATION-f5c842?style=flat-square&labelColor=3d1f00&logo=googlecolab&logoColor=f5c842"/>

```python
from sklearn.metrics import (
    accuracy_score, f1_score, roc_auc_score,
    classification_report, confusion_matrix, mean_squared_error
)

y_pred = model.predict(X_test)

# Classification
print(f"Accuracy  : {accuracy_score(y_test, y_pred):.4f}")
print(f"F1 Score  : {f1_score(y_test, y_pred, average='weighted'):.4f}")
print(f"ROC-AUC   : {roc_auc_score(y_test, y_pred_proba):.4f}")
print(classification_report(y_test, y_pred))

# Regression
mse  = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)
print(f"RMSE: {rmse:.4f}")
```

**Metric Cheatsheet:**

| Metric | Formula | Use When |
|--------|---------|---------|
| **Accuracy** | TP+TN / Total | Balanced classes |
| **Precision** | TP / (TP+FP) | False positives are costly |
| **Recall** | TP / (TP+FN) | False negatives are costly |
| **F1 Score** | 2·P·R / (P+R) | Imbalanced classes |
| **ROC-AUC** | Area under ROC | Probability ranking quality |
| **MCC** | Balanced even if imbalanced | Fraud, medical diagnosis |

---

### 6. Hyperparameter Tuning

<img src="https://img.shields.io/badge/PHASE_06-TUNING-f5c842?style=flat-square&labelColor=3d1f00&logo=optuna&logoColor=f5c842"/>

```python
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV
import optuna

# Method 1 — Grid Search (exhaustive)
param_grid = {
    "n_estimators": [100, 300, 500],
    "max_depth":    [5, 10, 20, None],
    "min_samples_split": [2, 5, 10],
}
gs = GridSearchCV(RandomForestClassifier(), param_grid,
                  cv=5, scoring="f1", n_jobs=-1, verbose=1)
gs.fit(X_train, y_train)
print("Best params:", gs.best_params_)

# Method 2 — Optuna (Bayesian — much faster)
def objective(trial):
    n_est = trial.suggest_int("n_estimators", 100, 1000)
    depth = trial.suggest_int("max_depth", 3, 20)
    lr    = trial.suggest_float("learning_rate", 1e-4, 0.3, log=True)
    model = xgb.XGBClassifier(n_estimators=n_est, max_depth=depth,
                               learning_rate=lr, random_state=42)
    model.fit(X_train, y_train)
    return f1_score(y_val, model.predict(X_val))

study = optuna.create_study(direction="maximize")
study.optimize(objective, n_trials=100)
print("Best:", study.best_params)
```

---

### 7. Overfitting & Regularization

<img src="https://img.shields.io/badge/PHASE_07-REGULARIZATION-f5c842?style=flat-square&labelColor=3d1f00&logo=keras&logoColor=f5c842"/>

```
Underfitting        Just Right         Overfitting
─────────────       ───────────        ───────────
High train loss     Low train loss     Very low train loss
High val loss       Low val loss       Very high val loss
Model too simple    ✓ Generalized!     Model memorized train
```

**Fixes for overfitting:**

```python
# L1 / L2 regularization
from tensorflow.keras import regularizers
layers.Dense(128, kernel_regularizer=regularizers.l2(0.001))

# Dropout — randomly zero neurons during training
layers.Dropout(0.3)

# Early stopping — halt when val loss stops improving
callbacks.EarlyStopping(monitor="val_loss", patience=10,
                        restore_best_weights=True)

# Cross-validation — more robust generalization estimate
from sklearn.model_selection import StratifiedKFold
skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for fold, (tr_idx, val_idx) in enumerate(skf.split(X, y)):
    ...
```

---

### 8. Deploy

<img src="https://img.shields.io/badge/PHASE_08-DEPLOY-f5c842?style=flat-square&labelColor=3d1f00&logo=docker&logoColor=f5c842"/>

```python
# Save model
import joblib
joblib.dump(rf, "models/random_forest.pkl")      # sklearn
model.save("models/dnn_model.keras")              # keras

# Load & serve
loaded_model = joblib.load("models/random_forest.pkl")
prediction   = loaded_model.predict(new_data)

# FastAPI serving endpoint
from fastapi import FastAPI
import numpy as np, joblib

app   = FastAPI()
model = joblib.load("models/random_forest.pkl")

@app.post("/predict")
def predict(features: list[float]):
    X   = np.array(features).reshape(1, -1)
    X_s = scaler.transform(X)
    return {"prediction": int(model.predict(X_s)[0]),
            "probability": float(model.predict_proba(X_s)[0][1])}
```

---

## ✦ Algorithm Comparison

<div align="center">

```mermaid
quadrantChart
    title Algorithm Selection Guide
    x-axis Low Interpretability --> High Interpretability
    y-axis Low Accuracy --> High Accuracy
    quadrant-1 Use with Caution
    quadrant-2 Production Ready
    quadrant-3 Only for Baselines
    quadrant-4 Research & Explore
    Neural Network: [0.1, 0.95]
    XGBoost: [0.35, 0.92]
    Random Forest: [0.4, 0.88]
    SVM: [0.3, 0.82]
    Decision Tree: [0.85, 0.72]
    KNN: [0.7, 0.68]
    Logistic Regression: [0.9, 0.75]
    Naive Bayes: [0.88, 0.62]
```

</div>

---

## ✦ Project Structure

```
📦 supervised-learning/
├── 📁 data/
│   ├── 📄 raw/               ← original datasets
│   └── 📄 processed/         ← cleaned, engineered features
├── 📁 notebooks/
│   ├── 📓 01_eda.ipynb        ← exploratory analysis
│   ├── 📓 02_features.ipynb   ← feature engineering
│   └── 📓 03_modeling.ipynb   ← train & evaluate
├── 📁 src/
│   ├── 📄 preprocess.py       ← data pipeline
│   ├── 📄 model.py            ← model architectures
│   ├── 📄 train.py            ← training loop
│   ├── 📄 evaluate.py         ← metrics & plots
│   └── 📄 predict.py          ← inference
├── 📁 models/                 ← saved .pkl / .keras files
├── 📁 outputs/                ← plots, logs, reports
├── 📄 requirements.txt
└── 📄 README.md
```

---

## ✦ Quickstart

```bash
# Clone
git clone https://github.com/yourusername/supervised-learning.git
cd supervised-learning

# Install
pip install -r requirements.txt

# Train
python src/train.py --model xgboost --epochs 200 --cv 5

# Evaluate
python src/evaluate.py --model models/xgboost_best.pkl

# Serve
uvicorn src.serve:app --reload --port 8000
```

---

## ✦ Resources

| Resource | Description | Link |
|----------|-------------|------|
| 📖 ESL Book | Elements of Statistical Learning | [web.stanford.edu](https://web.stanford.edu/~hastie/ElemStatLearn/) |
| 🎓 Andrew Ng ML | Classic foundational course | [coursera.org](https://www.coursera.org/learn/machine-learning) |
| 🔬 Scikit-Learn | Official documentation & examples | [scikit-learn.org](https://scikit-learn.org/) |
| ⚡ XGBoost Docs | Gradient boosting deep dive | [xgboost.readthedocs.io](https://xgboost.readthedocs.io/) |
| 🏆 Kaggle | Real datasets & competitions | [kaggle.com](https://www.kaggle.com/) |
| 🤗 Papers With Code | SOTA benchmarks | [paperswithcode.com](https://paperswithcode.com/) |

---

## ✦ Contributing

```
1.  Fork → 🍴  github.com/yourusername/supervised-learning
2.  Branch →   git checkout -b feat/your-algorithm
3.  Code →     implement + document + test
4.  Commit →   git commit -m "feat: add CatBoost baseline"
5.  PR →       open a pull request with benchmark results
```

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&weight=700&size=18&pause=3000&color=F5C842&background=1A0A0000&center=true&vCenter=true&width=600&lines=✦+If+this+helped+you%2C+leave+a+⭐+✦" alt="star prompt"/>

[![Stars](https://img.shields.io/github/stars/yourusername/supervised-learning?style=flat-square&color=f5c842&labelColor=3d1f00&logo=github&logoColor=f5c842)](https://github.com/yourusername/supervised-learning)
[![Forks](https://img.shields.io/github/forks/yourusername/supervised-learning?style=flat-square&color=f5c842&labelColor=3d1f00&logo=git&logoColor=f5c842)](https://github.com/yourusername/supervised-learning)

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:1a0a00,40:3d1f00,80:7c4a00,100:c8860a&height=120&section=footer&text=Learn.%20Train.%20Predict.&fontSize=28&fontColor=ffd700&fontAlignY=55&animation=twinkling" width="100%"/>

*Crafted with* `📐 math` *+* `☕ coffee` *+* `🔥 gradient descent`

</div>
