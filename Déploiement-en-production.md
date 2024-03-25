# Configuration du Projet

Ce document fournit des instructions sur la configuration et le déploiement du projet "Evaluetonsavoir". Le projet se compose d'un backend et d'un frontend, qui sont conteneurisés et peuvent être déployés via Docker.

# Backend

Le backend du projet est disponible à l'image Docker suivante :

Image Docker: [evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend](https://hub.docker.com/repository/docker/evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend/general)

# Frontend

Le frontend du projet est disponible à l'image Docker suivante :

Image Docker: [evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend](https://hub.docker.com/repository/docker/evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend/general)

# Déploiement Docker Compose (recommandé)

```
version: '3.8'

services:
  evalsa_backend:
    image: evaluetonsavoir/ets-pfe042-evaluetonsavoir-backend
    container_name: evalsa_backend
    ports:
      - "3001:3001"
    environment:
      - PORT=3001
      - MONGO_URI=mongodb://localhost:27017/ma_base_de_donnees
      - MONGO_DATABASE=mon_application_db
      - EMAIL_SERVICE=gmail
      - SENDER_EMAIL=monadresse@gmail.com
      - EMAIL_PSW=monmotdepasse
      - JWT_SECRET=monsecretJWT
      - FRONTEND_URL=http://localhost:3001
    depends_on:
      - evalsa_mongo
    restart: unless-stopped

  evalsa_frontend:
    image: evaluetonsavoir/ets-pfe042-evaluetonsavoir-frontend
    container_name: evalsa_frontend
    ports:
      - "3000:3000"
    environment:
      - VITE_BACKEND_URL=http://localhost:3000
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

# Déploiement Docker CLI

1. Assurez-vous d'avoir Docker installé sur votre système.

2. Exécutez la commande suivante pour démarrer la base de donnée :
```
docker run -d -p 27017:27017 \
--name mongodb mongo
-restart unless-stopped \
```

2. Exécutez la commande suivante pour démarrer le backend :+1: 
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

