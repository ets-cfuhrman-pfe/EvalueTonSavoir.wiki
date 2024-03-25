## Options de Configuration Backend

_Remarque : Ce sont toutes les options de configuration. N'hésitez pas à ouvrir une PR si vous en voyez qui manquent._

| Variable d'Environnement | Description | Exemple | Optionnel |
|---|---|---|---|
| `PORT` | Le port sur lequel l'application fonctionne | 3001 | non facultatif |
| `MONGO_URI` | La chaîne de connexion pour se connecter à la base de données mongodb | mongodb://localhost:27017/ma_base_de_donnees | non facultatif |
| `MONGO_DATABASE` | Le nom souhaité pour la base de données | mon_application_db | non facultatif |
| `EMAIL_SERVICE` | Le service utilisé pour les e-mails | gmail | non facultatif |
| `SENDER_EMAIL` | L'adresse e-mail utilisée pour l'envoi | monadresse@gmail.com | non facultatif |
| `EMAIL_PSW` | Le mot de passe de l'adresse e-mail | monmotdepasse | non facultatif |
| `JWT_SECRET` | Le secret utilisé pour la gestion des JWT | monsecretJWT | non facultatif |
| `FRONTEND_URL` | URL du frontend, y compris le port | http://localhost:3001 | non facultatif |

## Options de Configuration Frontend

_Remarque : Ce sont toutes les options de configuration. N'hésitez pas à ouvrir une PR si vous en voyez qui manquent._

| Variable d'Environnement | Description | Exemple | Optionnel |
|---|---|---|---|
| `VITE_BACKEND_URL` | URL du backend, y compris le port | http://localhost:3000 | non facultatif |
| `VITE_AZURE_BACKEND_URL` | URL du backend, y compris le port | http://azurebackend:4400 | non facultatif |
