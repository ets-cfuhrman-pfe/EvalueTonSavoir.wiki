## Exemple de Déploiement avec Docker

1. **Création d'un Répertoire :** Créez un répertoire pour le déploiement de l'application Docker. Par exemple :
   ```sh
   mkdir EvalueTonSavoir
   cd EvalueTonSavoir
   ```

2. **Création de Fichiers Persistants :** Assurez-vous de créer les fichiers persistants nécessaires pour votre application Docker.

3. **Ajout du Fichier `.env` :** Incluez un fichier `.env` avec les configurations spécifiques de votre application Docker.

4. **Démarrage du Conteneur :** Utilisez la commande suivante pour démarrer le conteneur Docker. Assurez-vous de remplacer les valeurs entre crochets par vos propres configurations :
   ```sh
   docker run \
     ...
   ```

> Assurez-vous de personnaliser les valeurs entre crochets selon votre configuration.

### Exécution en Mode HTTPS

Cette méthode utilise la configuration HTTPS automatique de Caddy pour générer des certificats SSL, gérer les renouvellements et rediriger automatiquement vos visiteurs vers HTTPS. Pour la plupart des scénarios, c'est la méthode d'installation "préférée".

```sh
docker run \
  ...
```

> N'oubliez pas d'ajuster les valeurs entre crochets en fonction de votre configuration spécifique.

## Démarrage du Backend

> NOTE: IL FAUT AVOIR MONGODB INSTALLE

1. **Téléchargement et Installation de Node JS :** Assurez-vous d'avoir Node JS installé en téléchargeant la dernière version depuis [https://nodejs.org/en](https://nodejs.org/en).

2. **Clonage du Repo GitHub :** Utilisez la commande suivante pour cloner le référentiel GitHub :
   ```
   git clone [URL_du_repo]
   ```

3. **Installation du Projet :** Accédez au répertoire du projet et installez les dépendances avec la commande :
   ```
   npm install
   ```

4. **Lancement du Projet :** Démarrez le serveur en utilisant la commande :
   ```
   npm run dev
   ```

5. **Accès Local :** Ouvrez votre navigateur et accédez à l'URL indiquée dans la console (par exemple, http://localhost:4400).

## Démarrage du Frontend

1. **Téléchargement et Installation de Node JS :** Si ce n'est pas déjà fait, téléchargez et installez Node JS depuis [https://nodejs.org/en](https://nodejs.org/en).

2. **Démarrage du Backend :** Assurez-vous que le backend est en cours d'exécution et notez l'URL du serveur.

3. **Clonage du Repo GitHub :** Utilisez la commande suivante pour cloner le référentiel GitHub :
   ```
   git clone [URL_du_repo]
   ```

4. **Installation du Projet :** Accédez au répertoire du projet et installez les dépendances avec la commande :
   ```
   npm install
   ```

5. **Configuration du fichier `.env` :** Créez un fichier `.env` à la racine du projet et ajoutez les lignes suivantes en remplaçant `[URL_du_backend]` par l'URL du backend que vous avez notée :
   ```
   VITE_BACKEND_URL="[URL_du_backend]"
   ```

   > Attention, ne pas pousser ce fichier vers le repo.

6. **Lancement du Projet :** Démarrez le frontend avec la commande :
   ```
   npm run dev
   ```

7. **Accès Local :** Ouvrez votre navigateur et accédez à l'URL indiquée dans la console (par exemple, http://localhost:5173/).