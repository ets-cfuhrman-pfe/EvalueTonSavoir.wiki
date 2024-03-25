# Configuration du Projet

Ce document fournit des instructions sur la configuration et le déploiement du projet "Evaluetonsavoir". Le projet se compose d'un backend et d'un frontend, qui sont conteneurisés et peuvent être déployés via Docker.

# Backend

Le backend du projet est disponible à l'image Docker suivante :

Image Docker: [evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend](https://hub.docker.com/repository/docker/evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend/general)

# Frontend

Le frontend du projet est disponible à l'image Docker suivante :

Image Docker: [evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend](https://hub.docker.com/repository/docker/evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend/general)

# Déploiement Docker Compose (recommandé)

Cette section de la documentation présente le déploiement recommandé à l'aide d'un fichier `docker-compose`. Les configurations présentées ici vous permettent de déployer les composants nécessaires pour exécuter l'application Evalue Ton Savoir.

```yaml
version: '3.8'

services:
  evalsa_backend:
    image: evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend
    container_name: evalsa_backend
    ports:
      - "4400:4400"
    environment:
      - PORT=4400
      - MONGO_URI=mongodb://localhost:27017/ma_base_de_donnees
      - MONGO_DATABASE=mon_application_db
      - EMAIL_SERVICE=gmail
      - SENDER_EMAIL=monadresse@gmail.com
      - EMAIL_PSW=monmotdepasse
      - JWT_SECRET=monsecretJWT
      - FRONTEND_URL=http://localhost:5173
    depends_on:
      - evalsa_mongo
    restart: unless-stopped

  evalsa_frontend:
    image: evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend
    container_name: evalsa_frontend
    ports:
      - "5173:5173"
    environment:
      - VITE_BACKEND_URL=http://localhost:4400
      - VITE_AZURE_BACKEND_URL=http://azurebackend:4400
    restart: unless-stopped

  evalsa_mongo:
    image: mongo
    container_name: evalsa_mongo
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    restart: unless-stopped

```

Nous recommandons d'ajouter les conteneurs suivants au fichier `docker-compose` pour garantir le bon fonctionnement du serveur et pour prendre en charge le pipeline CI/CD :

- Watchtower : ce conteneur permet de mettre à jour automatiquement les images des autres conteneurs, assurant ainsi que l'application est toujours à jour et intégrant un processus de déploiement automatique pour le pipeline CI/CD.

- Nginx : ce conteneur est utilisé pour gérer les requêtes entrantes et pour assurer une connexion sécurisée via HTTPS.

Voici un exemple de configuration dans le fichier docker-compose.yml :
```yaml
version: '3.8'

services:
  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - WATCHTOWER_SCHEDULE=0 0 4 * * * # run every 4 hours
      - TZ=Canada/Toronto
      - WATCHTOWER_CLEANUP="true"
      - WATCHTOWER_DEBUG="true"
    restart: unless-stopped

  nginx:
...
```

 ⚠️ AVERTISSEMENT : si vous utilisez nginx, n'oubliez pas d'ajouter votre fichier de configuration. Voici un fichier de configuration en exemple : 
```
...
```









# Déploiement Docker CLI

1. Assurez-vous d'avoir Docker installé sur votre système.

2. Exécutez la commande suivante pour démarrer la base de donnée :
```
docker run -d -p 27017:27017 \
--name mongodb mongo
-restart unless-stopped \
```

2. Exécutez la commande suivante pour démarrer le backend : 
```
docker run -d -p 3001:3001 \
-e PORT=3001 \
-e MONGO_URI="mongodb://localhost:27017/ma_base_de_donnees" \
-e MONGO_DATABASE="mon_application_db" \
-e EMAIL_SERVICE="gmail" \
-e SENDER_EMAIL="monadresse@gmail.com" \
-e EMAIL_PSW="monmotdepasse" \
-e JWT_SECRET="monsecretJWT" \
-e FRONTEND_URL="http://localhost:3001" \
-restart unless-stopped \
evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend
```

3. Exécutez la commande suivante pour démarrer le frontend :
```
docker run -d -p 3000:3000 \
-e VITE_BACKEND_URL="http://localhost:3000" \
-e VITE_AZURE_BACKEND_URL="http://azurebackend:4400" \
-restart unless-stopped \
evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend
```

4. Assurez-vous d'adapter les valeurs des variables d'environnement selon votre configuration.

