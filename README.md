# Groupe 7 – Mini-Projet Data Analyst

| Information | Détail |
|---|---|
| **Année universitaire** | 2026 – 2027 |
| **Établissement** | École Supérieure de Technologie d'Oujda |
| **Filière** |IDIA2 |
| **Module** | Analyse des données et visualisation avec python |
| **Intitulé du projet** | Analyse exploratoire du Pima Indians Diabetes Database |
| **Groupe** | Groupe 7 |
| **Réalisé par** | BOUYALA Ouissam – BENCHINECH Safae |
| **Encadré par** | Pr. TAHA-AMINE MIRI  |

## 1. Présentation du projet

Ce mini-projet s'inscrit dans le domaine de l'analyse des données appliquée à la santé publique. Il porte sur l'étude des facteurs de risque du diabète chez les femmes à partir de la **Pima Indians Diabetes Database**.

Dans ce projet, nous jouons le rôle de Data Analysts au sein d'un centre de recherche en santé publique. Notre objectif est d'analyser les données médicales afin d'identifier les principaux facteurs associés au diabète et de proposer des recommandations pour orienter une campagne de prévention.

## 2. Contexte et problématique

Le diabète est une maladie chronique qui représente un enjeu important de santé publique. Son dépistage précoce permet de mieux prévenir les complications et d'améliorer la prise en charge des personnes concernées.

Notre étude cherche à répondre à la problématique suivante :

**Quels signaux simples permettent de repérer les femmes à risque de diabète, et à qui une campagne de prévention doit-elle s'adresser en priorité ?**

Pour répondre à cette question, nous avons étudié les différences entre les femmes diabétiques et non diabétiques, en accordant une attention particulière au glucose, à l'IMC et à l'âge.

## 3. Objectifs du projet

- Explorer et comprendre le jeu de données.
- Identifier et traiter les valeurs manquantes ou suspectes.
- Comparer les caractéristiques médicales des femmes diabétiques et non diabétiques.
- Étudier la relation entre l'âge et le diabète.
- Identifier les facteurs les plus associés au diagnostic.
- Formuler des recommandations pour une campagne de prévention.

## 4. Présentation du dataset

Nous avons utilisé la **Pima Indians Diabetes Database**, disponible sur Kaggle et UCI.

Le jeu de données contient 768 observations et 9 variables : huit variables médicales et une variable correspondant au diagnostic.

| Variable | Description |
|---|---|
| Pregnancies | Nombre de grossesses |
| Glucose | Glycémie |
| BloodPressure | Pression artérielle diastolique |
| SkinThickness | Épaisseur du pli cutané |
| Insulin | Insulinémie à 2 heures |
| BMI | Indice de masse corporelle |
| DiabetesPedigreeFunction | Score d'hérédité |
| Age | Âge des patientes |
| Outcome | Diagnostic : 1 = diabétique, 0 = non diabétique |

## 5. Méthodologie adoptée

Notre analyse s'est déroulée en plusieurs étapes :

### 5.1 Exploration des données
- Découverte de la structure du dataset.
- Analyse de la répartition des diagnostics.
- Vérification de la qualité des données.

Figure 1 – Répartition des patientes selon le diagnostic

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/01_repartition.png

### 5.2 Nettoyage des données
Certaines variables contenaient des valeurs égales à zéro qui correspondaient à des mesures médicales manquantes ou suspectes.

Nous avons remplacé ces zéros par des valeurs manquantes, puis utilisé la médiane globale de chaque variable pour effectuer l'imputation.

Figure 2 – Valeurs nulles détectées dans les variables

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/02_zeros.png

### 5.3 Analyse et comparaison
- Comparaison des variables entre les deux groupes.
- Étude des corrélations avec le diagnostic.
- Utilisation du test de Mann-Whitney.
- Analyse du risque selon les tranches d'âge.
- Utilisation du test du Khi-deux.


Figure 3 – Comparaison des variables selon le diagnostic

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/03_comparaison.png

Figure 4 – Matrice de corrélation

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/04_correlations.png

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/04b_matrice_correlation.png


### 5.4 Visualisation
Création de graphiques pour faciliter l'interprétation des résultats et mettre en évidence les principales différences entre les groupes.


### 5.5 Recommandations
Proposition d'une stratégie de prévention en deux étapes : sensibilisation générale et dépistage prioritaire des profils présentant plusieurs facteurs de risque.

## 6. Technologies et bibliothèques utilisées

| Technologie | Utilisation |
|---|---|
| Python | Langage de programmation |
| Pandas | Manipulation et préparation des données |
| NumPy | Calculs numériques et tableaux |
| Matplotlib | Création de graphiques |
| Seaborn | Visualisation statistique |
| SciPy | Réalisation de tests statistiques |

## 7. Principales découvertes

L'analyse a permis de mettre en évidence plusieurs résultats :

- 268 patientes sur 768 sont diabétiques, soit 34,9 %.
- Le glucose est la variable la plus fortement associée au diagnostic, avec une corrélation de 0,49.
- L'IMC et l'âge présentent également des associations avec le diabète.
- Le taux de diabète passe de 21,6 % chez les femmes âgées de 21 à 30 ans à 48,4 % chez celles âgées de 31 à 40 ans.
- Le cumul de plusieurs facteurs est associé à une proportion plus élevée de diabète.

Figure 5 – Taux de diabète selon les tranches d'âge

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/05_age.png

Figure 6 – Relation entre l'IMC, le glucose  et le diagnostic

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/06_profils.png

Figure 7 – Comparaison des profils à risque

https://github.com/Benchinechsafae/Groupe7-Mini-Projet-Data-Analyst/blob/main/figures/07_profils_cibles.png

## 8. Recommandations

À partir des résultats obtenus, nous proposons une campagne de prévention en deux étapes :

1. **Sensibilisation générale :** informer les femmes présentant une obésité ou âgées de plus de 30 ans sur l'importance d'une alimentation équilibrée, de l'activité physique et du suivi médical.
2. **Dépistage prioritaire :** proposer un dépistage de la glycémie aux femmes présentant plusieurs facteurs de risque, notamment un glucose élevé, un IMC élevé et un âge de 30 ans ou plus.

Ces recommandations sont issues de l'analyse de l'échantillon étudié et ne constituent pas des critères de diagnostic médical.

## 9. Limites de l'étude

- La population étudiée est limitée aux femmes de la population Pima âgées de 21 ans et plus.
- L'insuline et l'épaisseur du pli cutané présentent de nombreuses valeurs manquantes.
- Les corrélations observées ne permettent pas d'établir une relation de causalité.
- Le nombre de patientes de plus de 60 ans est limité.

## 10. Organisation du projet

Le repository contient les éléments nécessaires pour consulter et reproduire notre travail :

- `README.md` : documentation générale du projet.
- `Notebook_Pima_Diabete.ipynb` : notebook contenant le code et les analyses.
- `Dossier figures` : contient les figures et les graphes de notre analyses.
- `data/` : données utilisées pour l'analyse.
- `data_nettoyer/` : Les données après nettoyage.

## 11. Équipe de réalisation

**Groupe 7 – Data Analysts**

- Membre 1 : Bouyala Ouissam
- Membre 2 : Benchinech Safae

## 12. Conclusion

Ce mini-projet nous a permis d'explorer les facteurs associés au diabète chez les femmes à partir d'un jeu de données médicales. L'analyse a notamment montré l'importance du glucose, de l'IMC et de l'âge dans l'identification des profils présentant un risque plus élevé.

Les résultats obtenus nous ont permis de proposer des recommandations visant à orienter les actions de sensibilisation et de prévention en santé publique.
