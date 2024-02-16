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

## Docker

Il s'agit d'un simple conteneur Node Docker afin de pouvoir héberger l'application sur nos serveurs.

## Principales Fonctions

### app.js

Serveur principal avec des routes HTTP.

### socket.js

Ce fichier configure la connexion entre les clients pour une session de quiz.

## Fichier pour tester l'API
[EvalueTonSavoir.postman_collection.json](https://github.com/louis-antoine-etsmtl/EvalueTonSavoir/files/14315172/EvalueTonSavoir.postman_collection.json)

## Routes

### **SOCKET** `create-room` Permet au professeur de créer une salle à partir d'un quiz

#### Paramètres

* `sentRoomName` le nom voulu pour la salle 

#### Retour

* Créer uen salle et confirme

### **SOCKET** `join-room` Permet à un étudiant de joindre une salle avec son username et le numéro de la salle

#### Paramètres

* `enteredRoomName`
* `username` 

#### Retour

* Ajoute l'étudiant à la salle et confirme

### **SOCKET** `next-question` Changer la question affiché dans la salle (sert aussi à partir le quiz au rythme du prof????)

#### Paramètres

* `roomName` 
* `question` ? la question live??

#### Retour

* prochaine question

### **SOCKET** `launch-student-mode` Permet de lancer le quiz au rythme de l'étudiant

#### Paramètres

* `roomName` 
* `questions` liste de questions

#### Retour

* retourne la premiere question

### **SOCKET** `end-quiz` Permet d'envoyer à tous que le quiz est terminé

#### Paramètres

* `roomName` 

#### Retour

* envoie à tous que le quiz est fini

### **SOCKET** `message` ?

#### Paramètres

* `data` ?

#### Retour

* rien? Affiche data dans la console

### **SOCKET** `disconnect` Permet à un étudiant de ce déconnecter de la salle et de libérer une place dans la salle

#### Paramètres

* _AUCUN_

#### Retour

* envoie à tous qu'un utilisateur c'est déconnecté avec so `socket.id`

### **SOCKET** `submit-answer` Permet à un étudiant de soumettre une réponsse au quiz

#### Paramètres

* `roomName`
* `username`
* `answer`
* `idQuestion`

#### Retour

* envoie à tous la réponsse ainsi que `roomName`, `username`, `answer`, `idQuestion`
