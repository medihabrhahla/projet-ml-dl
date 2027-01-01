Rapport final en PDF. Les figures vont dans `figures/`.

## À mettre ici

- Le fichier source du rapport, à partir du modèle commun (tâche A9)
- La version finale, par exemple `rapport_final.pdf`

| Partie | Tâches | Rôle |
|---|---|---|
| Page d'accueil, table des matières, listes des figures, des tables et des abréviations | A9 | P4 |
| Résumé, introduction générale, conclusion générale | B10 | P4 |
| Chapitre État de l'art, références | A12, B7 | P2 |
| Chapitre Données | B8 | P1 |
| Chapitre Modélisation : algorithmes, méthodologie | A10, A11 | P3 |
| Chapitre Modélisation : résultats et discussion | B9 | P4 |
| Annexe : tout le code, bien documenté | C2 | Commun |

12 à 14 pages hors annexe, interligne 1,5. Chaque chapitre a une petite introduction et une conclusion.

## Figures

Mettre les images en `.png` dans `figures/`, nommées avec le numéro du notebook puis le contenu, par exemple `02_knn_matrice_confusion.png`. Depuis un notebook :

```python
plt.savefig("../rapport/figures/02_knn_matrice_confusion.png", dpi=200, bbox_inches="tight")
```
