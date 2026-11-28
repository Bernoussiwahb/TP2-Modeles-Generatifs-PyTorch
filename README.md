# TP2 — Modèles génératifs avec PyTorch

## Objectif
Charger MNIST, entraîner, évaluer et explorer un classificateur discriminatif, un autoencodeur (AE) et un autoencodeur variationnel (VAE). Les GAN et la diffusion constituent le complément présent dans les notebooks du cours.

## Fichiers
- `TP2_Modeles_generatifs.ipynb` : première partie demandée dans Classroom.
- `TP2_Complement_GAN_Diffusion.ipynb` : extension GAN et diffusion.

## Installation (Python 3.11, UV, VS Code)
Dans le terminal du dossier du projet, avec UV déjà installé :

```powershell
uv init --python=3.11
uv venv
.\.venv\Scripts\Activate.ps1
uv add torch torchvision torcheval matplotlib numpy ipykernel
```

Dans VS Code, installer les extensions Python et Jupyter, ouvrir le notebook, sélectionner l'interpréteur `.venv`, puis exécuter toutes les cellules. Sous Linux/macOS, l'activation est `source .venv/bin/activate`.

## Google Colab (alternative si autorisée)
Importer le notebook, choisir un GPU si disponible et installer `torcheval` avec `%pip install torcheval` si nécessaire. Exécuter toutes les cellules puis enregistrer le notebook avec les résultats.

MNIST est téléchargé automatiquement. Ne pas versionner le dossier `data/`, l'environnement `.venv/` ou les poids générés.

## Validation
Les cellules ont été testées sur des données synthétiques en mode réduit. L'entraînement complet sur MNIST et la vérification des résultats visuels restent à exécuter dans l'environnement de travail.
