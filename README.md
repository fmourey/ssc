# **Projet de sciences sociales computationnelles**

# L’importance de l’âge dans les publications scientifiques sur la santé mentale

Auteurs
- **Naïs Atlan**
- **Florian Mourey**

Cours : Sciences Sociales Computationnelles  
Encadrant : Emilien Schultz  
Date : Février 2026 

L'objectif de ce rendu est de formuler une question de recherche en sciences sociales et de la traiter à l’aide d’un pipeline computationnel (collecte, traitement, analyse de données). Le cours mettant l’accent sur le traitement automatique du langage (NLP), nous avons choisi de mettre en oeuvre ces méthodes afin d’analyser un corpus textuel et d’en tirer des résultats interprétables. 

## Rapport complet

Le rendu complet est disponible ici :  
[Télécharger le rapport (PDF)](rapport_SSC2026_Atlan_Mourey.pdf)

## Lancer le code 
Pour assurer la reproductibilité du traitement des données, nous avons souhaité partagé notre code. Voici des explications pour le lancer sur votre machine

### Installer les dépendances
Créer un environnement virtuel puis installer les librairies nécessaires :
```
python -m venv .venv
.venv/Scripts/activate  # Windows
source .venv/bin/activate  # macOS / Linux

pip install -r requirements.txt
```

### Clé API OpenAlex
Créer un fichier cred.yaml à la racine du projet contenant votre clé API OpenAlex :
```
token-openalex: VOTRE_CLE_API
```

### Collecter les données 
Exécuter les cellules du notebook :
```
data_collect.ipynb
```
Ce notebook interroge l’API OpenAlex avec le mot-clé "santé mentale", récupère les métadonnées des publications, reconstruit les abstracts et sauvegarde les données brutes dont l'abstract est non vide dans le dossier data/.

### Clé API LLM
Créer un fichier config.yaml contenant la clé API permettant d’interroger le modèle Llama 3.3 :
```
api_key : VOTRE_CLE_API
```

### Classifier les publications
Exécuter les cellules du notebook :
```
classifier.ipynb
```
Ce notebook réalise trois classifications successives :
1. vérification que la publication traite effectivement de santé mentale
2. détection de la mention explicite d’une catégorie d’âge
3. classification par groupe d’âge : enfants, jeunes / adolescents, adultes, seniors.

### Résultats
Les fichiers générés se trouvent dans le dossier data/ :
- data.xlsx : données brutes collectées via OpenAlex (mot-clé "santé mentale" dans le titre ou l’abstract)
- data_mental_health_or_not.xlsx : résultat du premier classificateur (filtrage thématique)
- data_age_or_not.xlsx : résultat du second classificateur (mention de l’âge)
- data_classified.xlsx : résultat final avec annotation des catégories d’âge.

Les figures produites lors de l’analyse sont disponibles dans le dossier figures/.
