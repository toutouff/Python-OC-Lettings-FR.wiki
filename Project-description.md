# Objectifs

**Mettre à l'échelle une application Django en utilisant une architecture modulaire**

ce projet est base sur un fork du repo suivant : 

[Python-OC-Lettings-FR](https://github.com/OpenClassrooms-Student-Center/Python-OC-Lettings-FR)


1) Réduction de la dette technique

 - Corriger la pluralisation des noms de modèles dans le site d'administration

 - Créer 2 applications *lettings* et *profiles* pour séparer les fonctionnalités de l'application

 - Développer une suite de tests

2) Ajout d'un pipeline CI/CD grace au github workflow/actions 

	1) *Compilation* : exécuter le linting et la suite de tests (sur toutes les branches)

	2) *Conteneurisation* : construire et push une image du site avec [Docker](https://www.docker.com) (si étape i. réussie, branche *master* uniquement)

	3) *Déploiement* : mettre en service le site avec render (si étape ii. réussie, branche *production* uniquement)

3) Surveillance de l'application et suivi des erreurs via [Sentry](https://sentry.io/welcome/)

### Liens rapides :

- **[Images Docker disponibles](https://hub.docker.com/r/tounecharp/oc_lettings)**

- **[Application déployée sur Render](https://oc-lettings.onrender.com)**

- **[Exemple d'erreur sur Sentry](https://sentry.io/share/issue/0d3464c341cb4269809496e18d7c78aa/)**
