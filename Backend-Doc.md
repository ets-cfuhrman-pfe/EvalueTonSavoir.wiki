## À Propos

Ce projet utilise Node.js Express pour créer un backend simple pour l'application.

## Bibliothèques

Ce projet utilise les bibliothèques suivantes :

* `nodemon` pour les tests
* `cors`
* `express`
* `jest` pour les tests
* `socket.io`
* `socket.io-client`
* `dotenv` pour les variables d'environnement
* `bcrypt` pour hasher les mots de passe
* `mongodb` pour se connecter à la base de données
* `nodemailer` pour envoyer des e-mails
* `jsonwebtoken` pour la création de sessions utilisateurs
* `multer` ?
* `jest` pour les tests
* `nodemon` pour les tests
* `supertest` pour les tests

## Docker

Il s'agit d'un simple conteneur Node Docker afin de pouvoir héberger l'application sur nos serveurs.

## Principales Fonctions

### app.js

Serveur principal avec des routes HTTP.

### socket.js

Ce fichier configure la connexion entre les clients pour une session de quiz.

## Routes API

Vous pouvez consulter toutes les routes utilisables du backend ici : https://documenter.getpostman.com/view/32663805/2sA2rCU28v

## Routes Socket
> Cette section de la documentation est encore en création, il se peut qu'elle soit inexacte.

### SOCKET `create-room` - Permet au professeur de créer une salle à partir d'un quiz

#### Paramètres

* `sentRoomName` : le nom souhaité pour la salle

#### Retour

* Crée une salle et confirme

### SOCKET `join-room` - Permet à un étudiant de rejoindre une salle avec son username et le numéro de la salle

#### Paramètres

* `enteredRoomName`
* `username` 

#### Retour

* Ajoute l'étudiant à la salle et confirme

### SOCKET `next-question` -  Change la question affichée dans la salle (sert aussi à démarrer le quiz au rythme du professeur?)

#### Paramètres

* `roomName` 
* `question` : la question en direct?

#### Retour

* Prochaine question

### SOCKET `launch-student-mode` - Permet de lancer le quiz au rythme de l'étudiant

#### Paramètres

* `roomName` 
* `questions` : liste de questions

#### Retour

* Retourne la liste des questions aux étudiants

### SOCKET `end-quiz` - Permet d'envoyer à tous que le quiz est terminé

#### Paramètres

* `roomName` 

#### Retour

* Envoie à tous que le quiz est fini

### SOCKET `message` - ?

#### Paramètres

* `data` ?

#### Retour

* rien? Affiche data dans la console

### SOCKET `disconnect` - Permet à un étudiant de se déconnecter de la salle et de libérer une place dans la salle

#### Paramètres

* _AUCUN_

#### Retour

* Envoie à tous qu'un utilisateur s'est déconnecté avec son `socket.id`

### SOCKET `submit-answer` - Permet à un étudiant de soumettre une réponse au quiz

#### Paramètres

* `roomName`
* `username`
* `answer`
* `idQuestion`

#### Retour

* Envoie à tous la réponse ainsi que `roomName`, `username`, `answer`, `idQuestion`
