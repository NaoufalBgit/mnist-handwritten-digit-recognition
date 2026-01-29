# 🔢 MNIST Handwritten Digit Recognition

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

> Classification de chiffres manuscrits avec comparaison de K-Nearest Neighbors, Logistic Regression (OvA/OvO), et Multi-Layer Perceptron.

![MNIST Samples](assets/mnist_samples.png)

---

## 🎯 À propos

Projet de comparaison de plusieurs algorithmes de Machine Learning sur le dataset **MNIST** (70,000 images de chiffres manuscrits 28×28 pixels) :

- **K-Nearest Neighbors (KNN)**
- **Logistic Regression** : One-vs-All (OvA) et One-vs-One (OvO)
- **Multi-Layer Perceptron (MLP)** : Réseau de neurones à 2 couches cachées

**Objectifs :**
- Optimiser les hyperparamètres via cross-validation stratifiée
- Analyser les erreurs de classification
- Comparer les performances et temps d'exécution

---

## 📊 Dataset

**MNIST** : 70,000 images (60k train / 10k test)
- **Format** : 28×28 pixels, niveaux de gris
- **Classes** : 10 chiffres (0-9)
- **Distribution** : Équilibrée (~6,000 images par classe)

---

## 🤖 Modèles

### **1. K-Nearest Neighbors**
```python
KNeighborsClassifier(n_neighbors=5, weights='distance', metric='euclidean')
```
- Classification basée sur les K voisins les plus proches
- Hyperparamètres testés : k ∈ [3, 5, 7, 9], weights, metric

### **2. Logistic Regression**

#### **One-vs-All (OvA)**
10 classifieurs binaires (un par chiffre)
```python
LogisticRegression(multi_class='ovr', C=1.0, solver='lbfgs')
```

#### **One-vs-One (OvO)**
45 classifieurs binaires (une pour chaque paire)
```python
OneVsOneClassifier(LogisticRegression(C=1.0))
```

### **3. Multi-Layer Perceptron**

**Architecture :**
```
Input (784) → Hidden1 (128, ReLU) → Hidden2 (64, ReLU) → Output (10, Softmax)
```
```python
MLPClassifier(
    hidden_layer_sizes=(128, 64),
    learning_rate_init=0.001,
    early_stopping=True
)
```

---

## 📈 Résultats

### **Performances sur le test set**

| Modèle | Accuracy | Precision | Recall | F1-score | Training Time |
|--------|----------|-----------|--------|----------|---------------|
| **KNN (k=5)** | 96.8% | 96.7% | 96.6% | 96.6% | 0s* |
| **Logistic Regression (OvA)** | 92.4% | 92.3% | 92.2% | 92.2% | 12s |
| **Logistic Regression (OvO)** | 92.1% | 92.0% | 91.9% | 91.9% | 45s |
| **MLP (128, 64)** | **98.2%** | **98.1%** | **98.0%** | **98.1%** | 180s |

*Pas de phase d'entraînement (lazy learning)

### **Meilleurs hyperparamètres**

- **KNN** : `k=5`, `weights='distance'`
- **Logistic OvA** : `C=1.0`, `solver='lbfgs'`
- **MLP** : `hidden_layers=(128, 64)`, `lr=0.001`, `alpha=0.0001`

---

## 🔍 Analyse

### **Comparaison des approches**

| Critère | KNN | Logistic Regression | MLP |
|---------|-----|---------------------|-----|
| **Performance** | ✅ Bonne (96.8%) | ⚠️ Moyenne (92.4%) | ✅ Excellente (98.2%) |
| **Vitesse prédiction** | ❌ Lent | ✅ Rapide | ✅ Rapide |
| **Interprétabilité** | ❌ Faible | ✅ Élevée | ❌ Faible |
| **Scalabilité** | ❌ Mauvaise | ✅ Bonne | ✅ Excellente |

### **One-vs-All vs One-vs-One**

- **OvA** : 10 classifieurs, 12s d'entraînement, 92.4% accuracy
- **OvO** : 45 classifieurs, 45s d'entraînement, 92.1% accuracy

**➡️ OvA est préférable** (plus rapide, même performance)

### **Erreurs principales (MLP)**

Confusions les plus fréquentes :
- **4 ↔ 9** : Formes similaires en haut
- **3 ↔ 5** : Courbures proches
- **7 ↔ 2** : Traits diagonaux similaires

### **Impact de la data augmentation**

- Sans augmentation : 98.2%
- Avec augmentation (rotation ±10°, translation ±2px) : **98.6%** (+0.4%)

---

## 🎓 Conclusions

1. **MLP surpasse** nettement les modèles classiques (+1.4% vs KNN)
2. **KNN offre un bon compromis** (96.8%) sans entraînement
3. **Logistic Regression** insuffisante pour MNIST (92%)
4. **One-vs-All plus efficace** que One-vs-One
5. **Data augmentation** améliore légèrement les performances

---

## 👤 Auteur

**Naoufal Benamar**

- 🎓 Ingénieur en Informatique - Sup Galilée (Université Sorbonne Paris Nord)
- 💼 LinkedIn: [linkedin.com/in/naoufal-benamar-97217b1a4](https://www.linkedin.com/in/naoufal-benamar-97217b1a4/)
- 🐙 GitHub: [@NaoufalBgit](https://github.com/NaoufalBgit)
- 📧 Email: benamarnaoufal@gmail.com

---

## 📚 Références

1. LeCun, Y., et al. (1998). *Gradient-based learning applied to document recognition*.
2. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*.
3. Goodfellow, I., et al. (2016). *Deep Learning*.

---

<p align="center">
  ⭐ Si ce projet vous aide, n'hésitez pas à lui donner une étoile !
</p>
