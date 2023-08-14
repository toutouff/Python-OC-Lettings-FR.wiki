le site est base sur django 4 
utilisant une architecure modulaire il est composé de 3 application 
oc_letting_site qui correspond a la base du projet 
lettings qui regroup les model lettings et adresse ainsi que les view set correspondant 
profiles qui regroupe les model profiles ainsi que le view set associé 

le projet contient aussi des fichier static qui regroupe les ressource type image , police , ficher de style css
chaque application dispose de ses propre test unitaire qui test les bon ou mauvais chemin 
ainsi que ses propre templates (ficher de page HTML) en etendant le fichier HTML de base present dans le dossier template principale 

la base de donné est centralisé sous sqlite3 comportant une table par model 

la securisation ainsi que le suivit des log se fait grace a sentry 

le deploiment sarticule autour de docker qui permet de compile une image du projet , elle meme poste sur github 

les pipeline de CI/CD sont integré au repo github sous la forme de workflow qui se declanche a la suite de certaine action predefinis


## on pourait resumer le STACK a 

docker (application export)

ubuntu (backend os)

python (main backend language)

django (framework backend) + html Template (frontend)

django.testing  (extension of pytest)

coverage (code coverage by test) 

sentry (error management)

github action (CI/CD)

Render (web host)





 

