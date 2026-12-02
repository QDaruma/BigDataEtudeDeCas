# TP4 : comment la machine apprend

**Quentin Chamberlan**, FISA 5A (identifiant 12) · cours *Fondements et Application de Big Data*, partie
Machine Learning · 02/12/2026.

Mise en pratique du cours : régression linéaire `prix = f(km)` apprise par **descente de gradient codée à la
main**, en voyant l'apprentissage se faire : la droite `y = ax + b` se règle sur les voitures pendant que la
bille descend la courbe d'erreur `J(a, b)`, et la courbe `J(t)` (Train et Validation) se trace en direct.

![La droite se règle pendant que la bille descend la courbe d'erreur](figures/apprentissage_droite.gif)

Notebook : [`apprentissage_voitures.ipynb`](apprentissage_voitures.ipynb) (enregistré avec ses sorties,
29 tests sur 29).

## Le programme, comme au tableau

```
Data ← File                      pd.read_csv("voitures.csv")
init()                           init(a0, b0)
Répéter
    FonctionPerte()              fonction_perte(θ, X, y)          J = 1/(2n) Σ (y − y*)²
    MiseAJourParam()             mise_a_jour_param(θ, X, y, alpha) θ ← θ − alpha ∇J
    AfficheFonctPerte()          Affichage.affiche_fonct_perte(...)
Jusqu'à arrêt                    convergence, ou la perte de Validation remonte de plus de 1 %
```

La boucle `main` est la même pour la droite (2 paramètres) et pour le polynôme de degré 10 (11 paramètres)
de la partie 8.

## Contenu

| Partie | Ce qu'on fait | Résultat |
|---|---|---|
| 2. Data | 300 voitures simulées : `prix = 24 000 € − 70 € par 1 000 km + bruit (±2 000 €)`, écrites dans `voitures.csv` | loi connue, donc vérifiable |
| 4. Prétraitement | Train / Validation / Test = 180 / 60 / 60 ; `km` centré réduit avec la moyenne du Train | |
| 5. ML | Descente de gradient, `alpha` = 0,1, départ volontairement faux (pente positive) | convergence à t = 143 : `prix = −0,0699 × km + 23,92` (vraie loi : −0,070 et 24) |
| 5. ML | Lignes de niveau de `J(a, b)` avec et sans mise à l'échelle | sans mise à l'échelle : pas convergé en 2 000 itérations |
| 5. ML | Hyperparamètre `alpha` : 0,01 / 0,1 / 1 / 1,9 / 2,05 | 2,05 diverge (J ≈ 2·10¹⁴) |
| 5. ML | Minimum local sur `f(w) = w⁴ − 3w² + w` | départ à droite : bloqué en w = 1,13 |
| 6. Évaluation | Test (jamais vu) ; comparaison avec scikit-learn | RMSE 1,89 k€ (bruit : 2 k€), R² 0,879 ; mêmes `a`, `b` que scikit-learn à 10⁻⁴ |
| 7. Spark MLlib | La même régression avec `pyspark.ml` | mêmes `a`, `b` à 10⁻⁴ |
| 8. Sur-apprentissage | Polynôme de degré 10 sur 15 voitures, 200 000 itérations | J Val minimale à t = 29 (1,54), puis remonte à 2,55 pendant que J Train descend à 0,23 ; l'arrêt sur la Validation garde le modèle de t = 29 |
| 9. Déploiement | `a` et `b` sauvegardés dans `modeles/voiture_lineaire.json`, fonction `predire(km)` | 100 000 km → 16 927 € |

![Sur-apprentissage : la Validation remonte](figures/sur_apprentissage.gif)

## Lancer

Python 3.11 ; Java 8 ou 17 pour la partie 7 (Spark). Sous Windows, `winutils.exe` comme pour le TP3 (voir
[`../TP3_ID12/README.md`](../TP3_ID12/README.md)).

```bash
pip install numpy pandas matplotlib pillow scikit-learn "pyspark==3.5.*" jupyter
cd TP4
jupyter notebook apprentissage_voitures.ipynb
```

Dans Jupyter, les figures d'apprentissage bougent pendant l'exécution ; les GIF de `figures/` gardent
l'animation pour la lecture sur GitHub. Exécution complète : 1 à 3 minutes selon la machine (la partie 5 est ralentie
par l'affichage en direct ; les 200 000 itérations de la partie 8 prennent 35 à 50 s).
