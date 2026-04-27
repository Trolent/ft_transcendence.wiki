## Auth

 Méthode | Route | Description |
|---|---|---|
| POST | /api/auth/register | Inscription classique |
| POST | /api/auth/login | Connexion, retourne un JWT |
| GET | /api/auth/oauth/:provider | Redirection OAuth (google, github, 42) |
| GET | /api/auth/oauth/:provider/callback | Callback OAuth, retourne un JWT |

## Users and profile

| Méthode | Route | Description |
|---|---|---|
| GET | /api/users/me | Profil de l'utilisateur connecté |
| PATCH | /api/users/me | Modifier son profil (username, langue) |
| POST | /api/users/me/avatar | Upload d'avatar (multipart/form-data) |
| GET | /api/users/:id | Profil public d'un joueur |
| GET | /api/users/:id/stats | Stats WPM, précision, historique des courses |
| GET | /api/users/search?q= | Recherche de joueurs par username (avec pagination) |

## Friends

| Méthode | Route | Description |
|---|---|---|
| GET | /api/friends | Liste d'amis de l'utilisateur connecté |
| POST | /api/friends/:userId | Envoyer une demande d'ami |
| PATCH | /api/friends/:userId | Accepter ou bloquer une demande |
| DELETE | /api/friends/:userId | Supprimer un ami |

## Leaderboard

| Méthode | Route | Description |
|---|---|---|
| GET | /api/leaderboard | Top joueurs triés par WPM moyen (paginé) |

## Match

| Méthode | Route | Description |
|---|---|---|
| GET | /api/matches | Historique des courses de l'utilisateur connecté |
| GET | /api/matches/search?status= | Recherche de parties avec filtres |