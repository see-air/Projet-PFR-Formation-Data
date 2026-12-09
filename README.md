# 🏅 Projet Fil Rouge Formation Data: "Prédire les futurs champions olympiques de handball aux Jeux Olympiques de Paris 2024"

## <img width="37" height="36" alt="image" src="https://github.com/user-attachments/assets/d07fb4bc-a7cf-4e5d-a0b3-39be22851296" > Contexte du projet fil rouge 
Ce projet fil rouge a été réalisé tout au long de ma formation professionnelle de Data Analyst. Il avait pour objectif de mettre en pratique l'ensemble des connaissances théoriques et des compétences acquises en analyse de données, à travers la réalisation d'un projet concret. Ce travail a été mené en équipe de quatre personnes, favorisant ainsi la collaboration et le partage des compétences.

## 📌 Présentation du projet
Ce projet de Data Analysis et de Machine Learning a pour objectif de prédire les futurs champions olympiques de handball aux Jeux Olympiques de Paris 2024, à partir de l'analyse des performances historiques des équipes nationales lors des compétitions internationales.

L'idée est de mobiliser différentes compétences et technologies liées à la Data afin de construire une chaîne complète de traitement et d'exploitation des données (Data Pipeline), depuis la collecte des données jusqu'à leur visualisation et leur utilisation dans des modèles prédictifs.
 
<img width="945" height="374" alt="image" src="https://github.com/user-attachments/assets/26217c3d-fc4c-4a6f-b48f-a7124a4dad92" />

Pour réaliser ce projet, nous avons suivi plusieurs étapes :
-	**Réflexion :** Identifier les données nécessaires pour répondre à la problématique
-	**Data Collection (web scraping):** Récupérer les données identifiéessur internet
-	**Data Cleaning:** Nettoyer et préparer les données récupérées
-	**Preprocessing :** Transformer les données nettoyées
-	**Stokage des données:** Regrouper les données et Créer une base de données propres
-	**Machine Learning :** Developper de modèles prédictifs sous Python afin d'estimer les chances de victoire des différentes équipes nationales.
-	**Data Visualisation :** Créer de tableaux de bord interactifs sous Power BI pour analyser les résultats et présenter les prédictions.


## 🎯 Objectifs du projet
-	Collecter et structurer des données historiques relatives aux compétitions olympiques de handball.
- Concevoir une base de données fiable et exploitable.
- Mettre en place un processus de transformation et de préparation des données.
- Identifier les facteurs susceptibles d'influencer les performances des équipes nationales.
- Développer des modèles de Machine Learning capables de réaliser des prédictions.
- Restituer les analyses et les résultats à travers des visualisations interactives

## 🛠️Technologies et outils utilisés
Technologies :
- **a.	Python:** Pandas, Numpy, Matplotlib, BeautifulSoup, Selenium, Scikit Learn – Collecte, nettoyage, analyse des données et Machine Learning
- **b.	Knime:** Transformation et intégration des données (ETL)
- **c.	MySQL:** Stockage et structuration des données
- **d.	Power BI:** Visualisation et création de tableaux de bord
- **e.	Jira:** Organisation et suivi du projet

## 🔎 Déroulement du projet
  ### 1.	Collecte des données – Web Scraping
La première étape consiste à collecter les données nécessaires à l'analyse des performances des équipes nationales de handball. 
Nous nous sommes concentrés sur les experiences nationales et significatives passées suivantes : 
-	Résultats aux Jeux Olympiques précédents
-	Championnats Mondiaux
-	Championnats Euro, Asie, Afrique, Amérique du sud

Les données sont récupérées à partir de différentes sources disponibles sur Internet

<img width="945" height="462" alt="image" src="https://github.com/user-attachments/assets/d54eae7a-dff0-4928-9cac-5d2ee6257553" />



  ### 2.	Nettoyage et préparation des données - Python
Les données collectées font ensuite l'objet d'un travail de préparation comprenant notamment :
- Nettoyage et harmonisation des fichiers scrapés :
  * Renommage de colonnes
  * Calcul de l'âge à la place de la date de naissance dans les fichiers effectifs des équipes
  *	Conversion de type
  *	Retrait de colonnes
  *	Remplacement de valeurs

  ### 3.	Regroupement et transformation des données – Knime 
A ce stade, nous avons de nombreux fichiers, quasiment identiques. 

Afin de faciliter le travail par la suite, nous avons décidé de fusionner certains fichiers :
-	Les résultats des matchs lors des grandes compétitions depuis 2000 : nous avions un fichier par compétition soit 6 fichiers, nous souhaitions avoir un seul et unique fichier regroupant tous les matchs ;
-	Les calendriers des matchs des JO de 2024 : nous avions un fichier par poule que nous devions fusionner ;
-	Les statistiques sur les joueurs : nous avions un fichier par pays qualifié soit 12 fichiers, nous souhaitions avoir un seul et unique fichier regroupant tous les joueurs.
  
Ce travail a été effectué avec le logiciel KNIME. Nous aurions pu également utiliser le logiciel TALEND

  ### 4.	Création d une base de données - MySQL
A l’issue du nettoyage et du regroupement, et dans l’optique d’une industrialisation future de notre projet, nous avons décidé de créer une base de données pour regrouper et centraliser toutes les données récupérées. 
La base de données “pfr_db” a été crée sous MySQL et elle regroupent les tables suivantes :
-	“bilan_nations_jo_hommes_cleaned” : regroupe tous les classements des différentes nations aux JO depuis 1972
-	“classement_handball_01072024” : classement des équipes au rang mondial en 2024 (Rank, Nation, Points, Match_count)
-	“classement_handball_01072024” : classement des équipes au rang mondial en 2024 (Rank, Nation, Points, Match_count)
-	“Matchs_uniquement_2024_transforme” : regroupe les résultats de l’année 2024 
-	“Players_avec_id” : regroupe toutes les caractéristiques des joueurs (numéro, poste, nom, taille, buts, club, âge, pays, sélection)

  ### 5.	Machine Learning - Python
A partir des données préparées, différents modèles de Machine Learning sont développés sous Python afin d'identifier les tendances et les facteurs associés aux performances des équipes nationales. 

Bibliothèques utilisées : SCI-KIT LEARN, PANDAS, NUMPY, MATPLOTLIB et PLOTLY de PYTHON

L'objectif est de construire un modèle capable d'estimer les probabilités de victoire et de prédire les équipes susceptibles de remporter les prochaines compétitions olympiques.

Nous avons choisi les algorithmes de Machines Learning (classification) pour leurs capacités à capturer des relations complexes, leur robustesse et leur flexibilité. 
- RandomForestClassifier : construction d'une multitude d'arbres de décision sur des sous-échantillons du jeu de données et utilisation de la moyenne des prédictions des arbres
- DecisionTreeClassifier : partition des données en fonction de caractéristiques à chaque nœud pour créer un modèle de décisions qui prédit la valeur d'une variable cible en suivant les branches de l'arbre
- MLPClassifier : réseau de neurones artificiels à couches multiples, capable de capturer des relations non linéaires dans les données pour des tâches de classification

Resultats des predictions 
 <img width="945" height="270" alt="image" src="https://github.com/user-attachments/assets/c55ed217-e0d1-411f-a220-d31acfa55568" />


  ### 6. Visualisation des données – Power BI
#### - a.	 Caractéristiques des joueurs et composition des équipes : 
  *	Taille, Age 
 <img width="945" height="526" alt="image" src="https://github.com/user-attachments/assets/b39609b8-2d52-4228-bff8-f4a6a07564c3" />

  * Le nombre de sélections des joueurs
 <img width="945" height="536" alt="image" src="https://github.com/user-attachments/assets/04ad0525-e80f-46aa-ac52-bd45ab561145" />

#### - b.	Historique des nations qualifiées aux Jeux Olympiques
<img width="945" height="525" alt="image" src="https://github.com/user-attachments/assets/0c29e49b-d4b8-454e-9601-d1d9ab2eac4a" />
  
#### - c.	Classement mondial des équipes qualifiées au moment des JO
<img width="945" height="533" alt="image" src="https://github.com/user-attachments/assets/01717348-6cbe-477e-b9c5-2a26f2dc812a" />
  
<img width="945" height="534" alt="image" src="https://github.com/user-attachments/assets/b9aa12b4-2dde-463c-82a4-d7d36ca4de0e" />



 

####   - d.	Prediction – Resultat du machine leaning 

<img width="945" height="518" alt="image" src="https://github.com/user-attachments/assets/67475c62-4783-41b6-a0e2-a53b5c1eb1b0" />


## <img width="30" height="29" alt="image" src="https://github.com/user-attachments/assets/8c8d4e28-e307-40d8-8734-0035bf912cd9" /> Axes d’amélioration future de notre projet : 

-	Ajouter d'autres données (cartons, blessures, effectifs chaque année, effectifs des équipes non qualifiées...)
-	Prendre en compte l'influence du pays organisateur
-	Prédire le score des matchs
-	Distinction entre matchs de poules et phases finales pour les matchs nuls
-	Elargir le projet aux équipes féminines
-	Etudier les équipes masculines et féminines junior 

## <img width="35" height="33" alt="image" src="https://github.com/user-attachments/assets/988c9ce0-21b3-4af3-a4b4-75a763c488a5" /> Remerciements

Un grand merci à mes co-équipiers J., E. et B. pour ce joli travail collaboratif.  
Un grand merci à nos formateurs et toute l’équipe encadrante pour la transmissions de leurs savoirs et d’avoir rendu ce projet possible. 

## Lien

Ce projet a ete deposé et mis en ligne sur git hub a l origine sur le dossier suivant 
https://github.com/BilalDM2i/pfrgroupe2







