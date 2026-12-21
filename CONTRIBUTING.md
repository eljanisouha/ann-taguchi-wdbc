# Comment travailler avec Git dans ce projet

## Règles d'or
1. **Personne ne pousse directement sur `main`.** On travaille sur une branche, puis on ouvre une Pull Request (PR).
2. **Le code (notebook) appartient au Membre 1 seul.** Les autres demandent une expérience avec une *issue* « Demande d'expérience ».
3. **Un fichier par section du rapport**, dans `docs/report/`, nommé `Rapport_S03_Dataset_M3_v02.docx` (section, auteur, version). Ainsi deux personnes ne modifient jamais le même fichier.
4. **Les chiffres du rapport viennent uniquement de `results/`** (version taguée `v1.0`).
5. **Relecture croisée** : chaque PR est relue par la personne prévue (tableau ci-dessous) avant d'être fusionnée.

## Les relecteurs
| Auteur | Relu par |
|---|---|
| Membre 2 | Membre 3 |
| Membre 3 | Membre 4 |
| Membre 4 | Membre 5 |
| Membre 5 | Membre 2 |
| Membre 1 (notebook) | Membre 6 |
| Membre 6 (PowerPoint) | Membre 1 et l'auteur de chaque partie |

## Au quotidien
```bash
# première fois
git clone https://github.com/<proprietaire>/ann-taguchi-wdbc.git
cd ann-taguchi-wdbc

# avant de commencer chaque session
git switch main
git pull

# nouvelle branche pour sa tâche (nom : membreN/sujet)
git switch -c membre3/dataset-section

# ... travailler ...
git add docs/report/Rapport_S03_Dataset_M3_v01.docx
git commit -m "[S3] Premier brouillon du dataset (3.1 à 3.3)"
git push -u origin membre3/dataset-section
```
Ensuite, sur GitHub : bouton **Compare & pull request**, remplir le modèle, demander la relecture au relecteur prévu. Après approbation, **l'auteur** clique sur *Merge* puis supprime la branche.

## Messages de commit
Format : `[Section] verbe + quoi`. Exemples :
- `[S3] Ajoute la description des variables`
- `[S7.3] Corrige le tableau ANOVA`
- `[code] Ajoute le test de McNemar` (Membre 1 seulement)
- `[results] Régénère les résultats avec 10 seeds` (Membre 1 seulement)

Un commit = un changement compréhensible. Pas de message « modif » ou « test ».

## Versions des résultats
- `v0.9` : premiers résultats complets (brouillons).
- `v1.0` : **gel des résultats**, annoncé par le Membre 1. Après cette date, tout changement de chiffre est noté dans `CHANGELOG.md` et signalé à tous.

## Si quelque chose ne va pas
- Conflit de fusion : ne pas forcer (`--force` interdit). Demander de l'aide dans le groupe.
- Commit fait sur la mauvaise branche ou sur `main` : ne rien pousser et prévenir le Membre 1.
- Fichier Word « corrompu » : ne pas le supprimer, le restaurer avec `git restore <fichier>` ou depuis l'historique GitHub.
