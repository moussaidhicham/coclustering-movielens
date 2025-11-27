# Co-Clustering — Système de Recommandation (MovieLens 100K)

Projet étudiant — Co-Clustering spectral appliqué au dataset MovieLens 100K.

## Auteurs
- Hicham Moussaid
- Hmaze Abde Youssef

## Description
Notebook d'analyse et d'expérimentation qui implémente et compare :
- Co-Clustering spectral (SpectralCoclustering)
- SVD (TruncatedSVD)
- K-Means bipartite

Le notebook charge le dataset MovieLens 100K, réalise l'EDA, prétraitement, sélection du nombre de clusters, entraînement, calcul des moyennes par bloc et comparaison des méthodes.

## Fichiers
- `Notebook_Co_Clustering_Moussaid_&_Abde_Youssef.pdf.ipynb` : notebook principal

## Prérequis
Installer Python 3.8+ et les dépendances listées dans `requirements.txt`.

Installation rapide :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Exécution
Ouvrir le notebook dans Jupyter ou VS Code et exécuter les cellules (ordre top→down).



