# API Score — README 

But : cette API expose des endpoints consultés par un front pour suivre les résultats de l'équipe et le classement du championnat. Le front interroge l'API pour afficher les matchs, scores et classements ; l'ensemble front+API permet de suivre et historiser les résultats.

## Principe
- Backend (cette API) : gestion des matchs, résultats, équipes et consultation via endpoints REST.
- Front : interface utilisateur qui appelle les endpoints (`/api/...`) pour afficher et mettre à jour les données.
- Base de données : MySQL stocke les équipes, matchs et résultats.

## Lancer l’API en local (terminal)
1. Cloner le dépôt et aller dans le dossier du projet :
   - cd C:\Users\User\Desktop\apiscore
2. Installer les dépendances :
   - npm install
3. Préparer la base de données MySQL et variables d’environnement (voir section suivante).
4. Lancer l’API :
   - node index.js
5. Vérifier que l’API répond :
   - GET http://localhost:PORT/api/healthz (doit renvoyer ok true)

## Variables d’environnement nécessaires
Créez un fichier `.env` à la racine avec au moins les variables suivantes :

- Configuration du serveur
PORT=3000

- Configuration de la base de données MySQL (copiez depuis Aiven)
DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_NAME=

## Fichiers importants (dans ce dépôt)
- index.js / server.js : point d’entrée de l’application (démarrage du serveur, configuration middlewares).
- package.json / package-lock.json : dépendances et scripts npm.
- .gitignore : fichiers à ignorer dans Git.
- .env : configuration environnementale (port, DB, secrets).

## Endpoints principaux
- GET /api/healthz
  - Description : vérifie que l’API est en ligne.
  - Réponse : 200 OK { status: "ok" }

- GET /api/matches
  - Description : liste tous les matchs
  - Réponse : 200 OK [ { id, date, homeTeam, awayTeam, homeScore, awayScore, status } , ... ]
