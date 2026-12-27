# ANN + Taguchi sur WDBC : classification du cancer du sein

Un notebook Jupyter qui règle un réseau de neurones artificiels (MLP) avec la **méthode Taguchi** (plans L9 et L18) et l’évalue sur le jeu de données **Wisconsin Diagnostic Breast Cancer (WDBC)**.

Ce projet est une reproduction critique de l’article de Rahman et al. (2021).

- **Article de référence :** [Artificial neural network with Taguchi method for robust classification model to improve classification accuracy of breast cancer](https://pmc.ncbi.nlm.nih.gov/articles/PMC7924699/)
- **Jeu de données :** [Breast Cancer Wisconsin (Diagnostic), UCI](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

## Sommaire

- [Méthode](#méthode)
- [Principaux résultats](#principaux-résultats)
- [Livrables](#livrables)
- [Structure du dépôt](#structure-du-dépôt)
- [Prise en main](#prise-en-main)
- [Reproductibilité](#reproductibilité)
- [Équipe](#équipe)
- [Contribuer](#contribuer)
- [Références](#références)

## Méthode

1. **Découpage des données :** un jeu de test stratifié (15 %) est mis de côté et ne sert jamais au réglage.
2. **Réglage :** plan de Taguchi L9 (4 facteurs, 3 niveaux, 10 seeds par essai) avec un rapport S/N « plus grand = mieux ».
3. **Analyse :** tableau de réponse, ANOVA, prédiction et essai de confirmation.
4. **Évaluation :** accuracy, précision, rappel, F1, matrice de confusion et ROC-AUC, avec comparaison à un MLP par défaut (Wilcoxon, McNemar, validation croisée à 10 plis).
5. **Extensions :** balayage de 10 à 20 neurones pour répliquer l’article, et plan L18 avec davantage de facteurs.

## Principaux résultats

Meilleure configuration L9 : **8 neurones, taux d’apprentissage 0,01, activation logistique, taille de lot 64**.

Performances moyennes sur le jeu de test (86 patients, 30 seeds) :

| Modèle | Accuracy | Précision | Rappel | F1 | ROC-AUC |
|---|---|---|---|---|---|
| MLP réglé par Taguchi | 98,22 % | 98,44 % | 96,77 % | 97,59 % | 0,998 |
| MLP par défaut | 98,72 % | 100,00 % | 96,56 % | 98,25 % | 0,996 |

**À retenir :** le réglage Taguchi n’améliore pas l’accuracy par rapport au MLP par défaut. L’écart (0,5 point) représente moins d’un patient du jeu de test, et aucun facteur L9 n’est significatif dans l’ANOVA.

> Ces chiffres proviennent de la version v0.9. Voir [CHANGELOG.md](CHANGELOG.md) et [results/](results/) pour les valeurs à jour.

## Livrables

| Livrable | Emplacement |
|---|---|
| Notebook | [ANN_Taguchi_WDBC.ipynb](ANN_Taguchi_WDBC.ipynb) |
| Rapport (PDF) | [docs/report/](docs/report/) |
| Présentation (PowerPoint) | [Présentation G3](docs/ARTIFICIAL%20NEURAL%20NETWORKS%20%28ANN%29%20G3%20-%20Pr%C3%A9sentation.pptx) |

## Structure du dépôt

```text
ann-taguchi-wdbc/
├── ANN_Taguchi_WDBC.ipynb   # Notebook principal (sections 0 à 13, déjà exécuté)
├── data/                    # Jeu de données WDBC et sa description
├── results/                 # Tableaux (CSV), figures (PNG), key_results.json
├── docs/
│   ├── report/              # Rapport du projet
│   ├── ARTIFICIAL NEURAL NETWORKS (ANN) G3 - Présentation.pptx
│   └── ...                  # Répartition du travail, guide d’installation
├── requirements.txt         # Dépendances Python
├── CONTRIBUTING.md          # Règles de travail avec Git
├── CHANGELOG.md             # Historique des versions des résultats
└── README.md
```

## Prise en main

### Prérequis

[Anaconda](https://www.anaconda.com/download) ou Miniconda, et Git.

### Installation

Dans *Anaconda Prompt* (Windows) ou un terminal (macOS / Linux) :

```bash
git clone https://github.com/eljanisouha/ann-taguchi-wdbc.git
cd ann-taguchi-wdbc
conda create -n ann_taguchi python=3.12 -y
conda activate ann_taguchi
pip install -r requirements.txt
jupyter notebook
```

### Exécution

Ouvrez `ANN_Taguchi_WDBC.ipynb`, puis choisissez **Kernel > Restart & Run All**. La première exécution prend environ 2 à 3 minutes.

En cas de problème, consultez le [guide d’installation détaillé](docs/INSTALL_detailed.md) (en anglais).

## Reproductibilité

- Toutes les seeds aléatoires sont fixées. Les réglages se trouvent dans la section 0 du notebook.
- Utilisez les versions de `requirements.txt` (matplotlib 3.9 ou plus récent est requis).
- Les étapes longues sont mises en cache dans `.cache/`. **Supprimez ce dossier après toute modification du code ou des réglages.**

## Équipe

| Membre | Nom | GitHub | Responsabilité |
|---|---|---|---|
| 1 | Souha | [@eljanisouha](https://github.com/eljanisouha) | Notebook, résultats et README |
| 2 | Nouha | [@NouhaBsa](https://github.com/NouhaBsa) | Introduction, littérature ANN et Taguchi, références, assemblage du rapport |
| 3 | Acil | [@aciljouini](https://github.com/aciljouini) | Littérature WDBC, analyse de l’article, dataset, implémentation |
| 4 | Isra | [@issrabenissia](https://github.com/issrabenissia) | Méthodologie et expériences |
| 5 | Lobna | [@chtiouilobna7-cell](https://github.com/chtiouilobna7-cell) | Résultats, discussion et conclusion |
| 6 | Eya | [@EyaSettala](https://github.com/EyaSettala) | Présentation PowerPoint |

## Contribuer

Travaillez sur une branche puis ouvrez une Pull Request. Ne poussez pas directement sur `main`. Les règles complètes sont dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Références

- Rahman et al. (2021). Artificial neural network with Taguchi method for robust classification model to improve classification accuracy of breast cancer. *PeerJ Computer Science*, 7:e344. [Lire l’article](https://pmc.ncbi.nlm.nih.gov/articles/PMC7924699/)
- Breast Cancer Wisconsin (Diagnostic), *UCI Machine Learning Repository*. [Page du jeu de données](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
