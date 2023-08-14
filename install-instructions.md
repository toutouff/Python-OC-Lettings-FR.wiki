# Développement local

- `source venv/bin/activate` (MacOS et Linux) ou `venv\Scripts\activate` (Windows)

- `flake8`

## Tests unitaires

- `cd /path/to/Python-OC-Lettings-FR`

- `source venv/bin/activate` (MacOS et Linux) ou `venv\Scripts\activate` (Windows)

- `py manage.py test` ou coverage run manage.py test

## Base de données

- `cd /path/to/Python-OC-Lettings-FR`

- Ouvrir une session shell `sqlite3`

- Se connecter à la base de données `.open oc-lettings-site.sqlite3`

- Afficher les tables dans la base de données `.tables`

- Afficher les colonnes dans le tableau des profils, `pragma table_info(oc_lettings_site_profile);`

- Lancer une requête sur la table des profils, `select user_id, favorite_city from oc_lettings_site_profile where favorite_city like 'B%';`

- `.quit` pour quitter

## Site d'administration

- Aller sur http://127.0.0.1:8000/admin/

- Connectez-vous avec l'utilisateur `admin`, mot de passe `Abc1234!`
