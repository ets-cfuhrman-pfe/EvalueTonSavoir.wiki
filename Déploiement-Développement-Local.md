## Prérequis

- Assurez-vous d'avoir Node JS installé en téléchargeant la dernière version depuis [https://nodejs.org/en](https://nodejs.org/en).

- Ensuite, assurez vous d'avoir accès à un serveur MongoDB de développement

- Cloner le projet : 
   ```
   git clone https://github.com/louis-antoine-etsmtl/EvalueTonSavoir.git
   ```

## Étape 1 - Démarage du backend

1. Accédez au répertoire du projet 
   ```
   cd .\EvalueTonSavoir\server\
   ```

2. Assurez-vous de configurer le fichier `.env` avec les paramètres appropriés. Vous pouvez vous inspirer du fichier `.env.example`.
   [[Voir ici la doccumentation des configurations|Configurations]]

3. Installez les dépendances avec la commande :
   ```
   npm install
   ```

4. Démarrez le serveur en utilisant la commande :
   ```
   npm run dev
   ```

5. Ouvrez votre navigateur et accédez à l'URL indiquée dans la console (par exemple, http://localhost:4400).

## Étape 2 - Démarage du frontend

1. Accédez au répertoire du projet 
   ```
   cd .\EvalueTonSavoir\client\
   ```
> [!WARNING]
> Assurez-vous que le backend est en cours d'exécution et notez l'URL du serveur.

2. Assurez-vous de configurer le fichier `.env` avec les paramètres appropriés. Vous pouvez vous inspirer du fichier `.env.example`.
   [[Voir ici la doccumentation des configurations|Configurations]]

3. Installez les dépendances avec la commande :
   ```
   npm install
   ```

4. Démarrez le frontend avec la commande :
   ```
   npm run dev
   ```

5. Ouvrez votre navigateur et accédez à l'URL indiquée dans la console (par exemple, http://localhost:5173/).
