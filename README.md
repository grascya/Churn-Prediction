# Churn-Prediction

## Installation et Configuration

Suivez ces étapes pour configurer l'environnement du projet et exécuter le notebook localement :

### 1. Cloner le dépôt

```bash
git clone https://github.com/grascya/Churn-Prediction.git
cd Churn-Prediction
```

### 2. Créer et activer un environnement virtuel

**Avec Conda (Recommandé) :**

```bash
conda create -n churn_prediction python=3.11 -y
conda activate churn_prediction
```

**Ou avec `venv` :**

```bash
python -m venv venv
# Sur Windows :
venv\Scripts\activate
# Sur macOS/Linux :
source venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Lancer Jupyter Notebook
Une fois votre environnement virtuel activé et les dépendances installées, lancez simplement :
```bash
jupyter notebook
```
Ouvrez le notebook et exécutez toutes les cellules de haut en bas (**Run All**) pour reproduire l'analyse et générer le fichier `prediction.csv`.