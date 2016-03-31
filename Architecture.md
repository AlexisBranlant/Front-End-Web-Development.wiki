# Pourquoi définir une architecture front end ?  
• GARANTIR LA PERFORMANCE  
• GARANTIR LA PRODUCTIVITÉ  
• GARANTIR LA MAINTENABILITÉ & L’ÉVOLUTIVITÉ  

# Définir une architecture, c'est quoi réellement ?   
## 1 DÉFINIR LES CONVENTIONS  
Règles de nommage, découpage des composants, règles d’indentation  

## 2 CHOISIR LES BONNES MÉTHODES ET BONS  
Frameworks, méthodo css (bem, smacss, oocss…), bibliothèques js (backbone, reactjs…), pré et post-processeur (css
next, saas, less…)      

## 3 METTRE EN PLACE DES PROTOCOLES DE DÉVELOPPEMENT  
Système d’intégration continue (jenkins, docker, maven…), outils de linting (eslint, jshint…), task runners (webpack, grunt, gulp…)  


# Dossiers

## src
Le dossier _src_ est l'ensemble des développements

## tasks
Regroupe l'ensemble des tâches gulp
 
## dist
Le dossier _dist_ est le dossier livrable au client, il ne doit pas être versionné, ni recevoir de modification après sa génération.

## libs
Contient l'ensemble des librairies ne provenant pas de npm.

## utils 
Regroupe les utilitaires css et js

## config
Le dossier _config_ regroupe l'ensemble des fichiers de configuration : 
* _gulp.js_ contient l'ensemble des chemins pour des tâches

## node_modules
Regroupe l'ensemble des modules npm, indispensable au bon fonctionnement du projet (pre-installation et post-installation)
