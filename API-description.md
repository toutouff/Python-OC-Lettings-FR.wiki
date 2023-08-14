l'application ne dispose par reelement d'api ou d'enpoint d'api 

malgres cela 2 des 4 url disponible sur l'aplication (la page de base ne comptant pas dans les 4)

chaque application dispose d'une page d'acceuil accessible en suivant l'url : 
- https://url-of-the-app.co/lettings
liste tout les lettings
- https://url-of-the-app.co/profiles
liste tout les profiles

ainsi que d'une page de detail de l'objet :
- https://url-of-the-app.co/lettings/OBJECT_ID/
> ou object id correspond a l'id de lobjet souhaiter
affiche le detail du letting

- https://oc-lettings.onrender.com/profiles/OBJECT_USER_USERNAME/
> ou OBJECT_USER_USERNAME correspond au nom d'utililsateur du User lié au profile 
affiche le detail du profile

si ceci ne sont pas trouve une page 404 sera retourne et l'erreur sera retrouné dans les log

