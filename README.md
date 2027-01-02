# Projet Machine Learning et Deep Learning

Projet du cours « Introduction au Machine Learning et Deep Learning », ENSIAS, filière BI&A, 2026-2027.

**Remise : lundi 4 janvier 2027 (heure à confirmer)**, imprimée et envoyée par e-mail dans un seul fichier `.zip` ou `.rar`.

## Sujet

- Problématique : prédire si une visite sur un site e-commerce aboutit à un achat (classification binaire)
- Jeu de données (données structurées) : [Online Shoppers Purchasing Intention](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset), UCI, 12 330 visites et 17 variables
- Variable cible : `Revenue` (achat ou non), 15,5 % d'achats

## Équipe et répartition (proposition)

| Membre | Code | Rapport |
|---|---|---|
| Aya Amiry | Exploration, prétraitement, KNN | Chapitre Données |
| Mohammed-Ihab Rhahla | Naive Bayes, arbre de décision | Chapitre État de l'art |
| Ayman Largou | SVM, MLP | Chapitre Modélisation : algorithmes, méthodologie |
| Meriem Laabarta | K-means, clustering hiérarchique, comparaison finale | Résultats, discussion, introduction et conclusion |

Chacun fait l'analyse des erreurs de ses propres algorithmes.

**Suivi des tâches :** [tableau GitHub Project](https://github.com/users/Ayman21-lar/projects/2)

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `data/raw/` | Données d'origine, jamais modifiées |
| `data/processed/` | Données nettoyées, produites par le notebook 01 |
| `notebooks/` | Code Python, un notebook par étape |
| `rapport/` | Rapport PDF et ses figures |

## Lancer le code

```bash
pip install -r requirements.txt
jupyter notebook
```

Exécuter ensuite les notebooks dans l'ordre de leur numéro.

## À faire

### Code (40 % de la note)

- [ ] Choisir la problématique et le jeu de données
- [ ] Explorer et prétraiter les données
- [ ] Séparer apprentissage et test, avec les mêmes données pour tous les algorithmes
- [ ] KNN, avec réglage des hyperparamètres
- [ ] Naive Bayes, avec réglage des hyperparamètres
- [ ] Arbre de décision, avec réglage des hyperparamètres
- [ ] SVM, avec réglage des hyperparamètres
- [ ] MLP, avec réglage des hyperparamètres
- [ ] K-means, sans la variable cible
- [ ] Clustering hiérarchique, sans la variable cible
- [ ] Analyse des erreurs, supervisé et non supervisé
- [ ] Tableaux comparatifs des résultats
- [ ] Commenter tout le code

### Rapport (60 % de la note)

12 à 14 pages hors annexe, interligne 1,5. Chaque chapitre a une petite introduction et une conclusion.

- [ ] Page d'accueil, résumé, table des matières
- [ ] Listes des figures, des tables et des abréviations
- [ ] Introduction générale
- [ ] Chapitre État de l'art
- [ ] Chapitre Données
- [ ] Chapitre Modélisation
- [ ] Conclusion générale
- [ ] Références
- [ ] Annexe : tout le code, bien documenté

### Remise

- [ ] Imprimer les livrables
- [ ] Envoyer par e-mail une seule archive : rapport PDF, code et données
