## Docker

### Lancement de l'application en local via la création d'une image Docker

- Télécharger et installer [Docker](https://docs.docker.com/get-docker/)

- Naviguer vers le répertoire du projet `cd /path/to/Python-OC-Lettings-FR`

- Confirmer que le fichier *.env* nécessaire a bien été créé (voir [Variables d'environnement](#env))

- Créer l'image `docker build -t <image-name> .` avec le nom de votre choix

- Utiliser la commande `docker run --rm -p 8000 --env-file .env <image-name>`, en remplaçant *image-name* par le nom de l'image créée

Vous pouvez accéder à l'application dans un navigateur via http://127.0.0.1:8000/

### Lancement de l'application en local via l'utilisation d'une image sur DockerHub

- Télécharger et installer [Docker](https://docs.docker.com/get-docker/)

- Aller sur le repository Docker : https://hub.docker.com/r/tounecharp/oc_lettings/

- Copier le tag de l'image de votre choix (de préférence le plus récent)

- Utiliser la commande `docker run --rm -p 8000 tounecharp/oc_lettings:<image-tag>`, en remplaçant *image-tag* par le tag de l'image souhaitée

Vous pouvez accéder à l'application dans un navigateur via http://127.0.0.1:8000/

