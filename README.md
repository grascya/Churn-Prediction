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

```bash
python -m ipykernel install --user --name=churn_prediction --display-name="Python (churn_prediction)"
jupyter notebook
```

Sélectionnez le noyau **Python (churn_prediction)** et exécutez les cellules de haut en bas pour reproduire l'analyse et générer le fichier `prediction.csv`.
