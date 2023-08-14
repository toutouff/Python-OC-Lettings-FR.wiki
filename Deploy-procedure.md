# Déploiement

## Prérequis

Afin d'effectuer le déploiement et l'intégration continue de l'application, les comptes suivants sont nécessaires :

- compte [GitHub](https://github.com/)

- compte [Docker](https://www.docker.com)

- compte [Render](https://www.render.com)

- compte [Sentry](https://sentry.io/welcome/)

## Description

Le déploiement de l'application est automatisé par un pipeline github actions.

lorsque des modification sont push sur le projet 
un workflow est declanché qui s'assurent de la validation des test et du linting 
ensuite l'utilisateur / developpeur doit creer une pull request et si elle est merged a la master branch alors une nouvelle version de l'image docker est publié
enfin si les modification apporté sont validé une pr peut etre creer de master vers production 
si celle si est validé alors le dernier workflow se declanche qui deploira la nouvelle version de l'application sur Render 

## Configuration
### Sentry

Après avoir créé un compte [Sentry](https://sentry.io/welcome/), créer un projet pour la plateforme Django. Le SENTRY_DSN sera disponible

La journalisation Sentry peut être testée en naviguant vers `/sentry-debug/`, localement (avec `runserver` ou une image Docker) et sur l'application déployée