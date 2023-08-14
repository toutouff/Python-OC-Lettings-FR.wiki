# installation pour un developement local 

l'instalation pour un developement local se trouve etre assez simple et rapide 
elle consiste en 3 etape :

## 1. clonnage locale du repo  

la premiere etape consiste comme souvent a cloner le repositoroy gitub dans la destination de votre choix 
> prenez en compte que dans les exemple si dessous nous partirons du principe que vous vous situez dans le dossier desiré sinon :
> `mkdir ~/path/to/desired/direcotry && cd ~/path/to/desired/direcory 

> `mkdir` creer un dossier a l'emplacement indiquer
 
> `~` indique que que l'on part de HOME la ou se trouve par exemple les dossier desktop(bureau),download,...

> `&&` permet d'executer une deuxieme instruction/commande sur une seul ligne 

> `cd` permet d'acceder au dossier creer dans la premiere instruction 

clonage :
`git clone https://github.com/toutouff/Python-OC-Lettings-FR.git`

cela devrait avoir creer un dossier nommé Python-OC-Lettings-FR dont le contenue est identique au repository 
## 2. instanciation de l'envirenment 

toujours au meme emplacement nous allons creer l'environement de travail virtuel a l'aide de venv 
>assurez vous que venv est present et accesible sur votre machine sinon :
>`pip install venv`

creation de l'environement :

`python -m venv venv`

un deuxieme dossier nommé venv devrait apparaitre au cote de Python-OC-Lettings-FR
pour l'activer :

`source venv/bin/activate`

pour le desactiver:
`deactivate`

>votre prompt devrait vous indiquer que l'environment est activé par un `(venv) $` 

ensuite installons les package necesaire au bon fonctionement de l'application 

`pip install -r Python-OC-Lettings-FR/requirements.txt`

normalement le projet a correctement ete instancier et vous devrier pouvoir le lancer 
pour ceci

activer l'environement 
`source venv/bin/activate`

delplacer vous dans le repertoire du projet: 
`cd Python-OC-Letting-FR`

et lancer le :
`python manage.py runserver 127.0.0.1:8000 --insecure 

> l'option --insecure permet de charger les fichier statique car le projet est en mode DEBUG=False 

> vous pouvez changer ca :
> `cd oc_lettings_site`

> ouvrez settings.py et remplacer la ligne DEBUG=False par DEBUG=True 

> attention cette modification implique une decouverte automatique des url si vous cherche a acceder a une page qui n'existe pas ce qui n'est pas valide pour la production

felicitation vous avez correctement cloner le projet ,instanciez un environement virtuel
avant d'effectuer des modification une bonne pratique est de creer une branche local pour vos modification 

`git checkout -b NomDeLaBranche`

## 3. Editeur de texte 

enfin une bonne pratique est d'ouvrir le projet a l'interieur d'un IDE (personellemnt PYcharm ) pour pouvoir lire les table SQL sans prendre le risque d'envoyer une mauvaise commande

## 4. Django Admin 

le site dispose d'une page d'administration accesible a l'adresse suivante  https://127.0.0.1:8000/admin 

nom d'utilisateur : admin 
mots de passe : Abc1234!