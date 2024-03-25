## Options de Configuration Backend

_Remarque : Ce sont toutes les options de configuration. N'hésitez pas à ouvrir une PR si vous en voyez qui manquent._

| Variable d'Environnement | Description | Exemple |
|---|---|---|
| `PORT` | Le port sur lequel l'application fonctionne | 3001 |
| `MONGO_URI` | La chaîne de connexion pour se connecter à la base de données mongodb | mongodb://localhost:27017/ma_base_de_donnees |
| `MONGO_DATABASE` | Le nom souhaité pour la base de données | mon_application_db |
| `EMAIL_SERVICE` | Le service utilisé pour les e-mails | gmail |
| `SENDER_EMAIL` | L'adresse e-mail utilisée pour l'envoi | monadresse@gmail.com |
| `EMAIL_PSW` | Le mot de passe de l'adresse e-mail | monmotdepasse |
| `JWT_SECRET` | Le secret utilisé pour la gestion des JWT | monsecretJWT |
| `FRONTEND_URL` | URL du frontend, y compris le port | http://localhost:3001 |

## Options de Configuration Frontend

_Remarque : Ce sont toutes les options de configuration. N'hésitez pas à ouvrir une PR si vous en voyez qui manquent._

| Variable d'Environnement | Description | Exemple |
|---|---|---|
| `VITE_BACKEND_URL` | URL du backend, y compris le port | http://localhost:3000 |
| `VITE_AZURE_BACKEND_URL` | URL du backend, y compris le port | http://azurebackend:4400 |