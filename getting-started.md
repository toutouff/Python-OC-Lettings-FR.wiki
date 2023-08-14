# Demarrage rapide 

le site est concu pour fonctioner avec github si vous souhaiter le demarer rapidement deux option s'offre a vous 

suiver l'etape d'instalation
	clonage du repo 
ensuite lancer le conteneur docker a l'aide de la comande 
`docker-compose up`

l'autre alternative si vous ne desirez pas developer et juste faire 'tourner' le projet est de 
telecharger l'image depuis Docker hub 

`docker pull tounecharp/oc_lettings`

enfin lancer l'image a l'aide de docker 

`docker run <nom_de_l_image> -P



- Télécharger et installer [Docker](https://docs.docker.com/get-docker/)

- Aller sur le repository Docker : https://hub.docker.com/r/tounecharp/oc_lettings/

- Copier le tag de l'image de votre choix (de préférence le plus récent)

- Utiliser la commande `docker run --rm -p 8000 tounecharp/oc_lettings:<image-tag>`, en remplaçant *image-tag* par le tag de l'image souhaitée

Vous pouvez accéder à l'application dans un navigateur via http://127.0.0.1:8000/

