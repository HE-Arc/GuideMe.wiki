# API Routes

| URL                 | Resources | Action | Description                |
| ------------------- | --------- | ------ | -------------------------- |
| api/user            | User      | GET    | Get user informations      |
| api/user/login      | User      | POST   | Login                      |
| api/user/register   | User      | POST   | Register                   |
| api/activity        | Activity  | GET    | Get activity information   |
| api/activity        | Activity  | POST   | Add activity               |
| api/activity        | Activity  | DELETE | Delete activity            |
| api/activity        | Activity  | PATCH  | Edit activity              |
| api/activity/search | Activity  | POST   | Search activities in range |
| api/rating          | Rating    | POST   | Add rating                 |
| api/rating          | Rating    | DELETE | Delete rating              |

# View Routes

| URL                  | Access    | Description                              |
| -------------------- | --------- | ---------------------------------------- |
| /                    | All       | Page d'accueil                           |
| /login               | All       | Page de login                            |
| /logout              | Connected | Déconnexion                              |
| /register            | All       | Page d'enregistrement                    |
| /search              | All       | Page de la map                           |
| /search/results      | All       | Page des resultats de la recherche       |
| /activity            | All       | Détails d'une activité                   |
| /activity/add_rating | Connected | Ajout d'un commentaire / note            |
| /activity/edit       | Owner     | Modification / Supression d'une activity |
| /activity/create     | Connected | Création d'une activité                  |

