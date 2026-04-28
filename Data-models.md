# Models

### User

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | auto-incrémenté |
| username | String unique | |
| email | String unique | |
| passwordHash | String nullable | null si OAuth uniquement |
| avatarUrl | String nullable | servi via `/uploads` |
| language | Enum (EN, FR, ES) | défaut : EN |
| status | Enum (ONLINE, IN_GAME, OFFLINE) | défaut : OFFLINE |
| createdAt / updatedAt | DateTime | auto |

### OAuthAccount

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | |
| provider | String | "google" / "github" / "42" |
| providerId | String | ID retourné par le provider |
| userId | FK → User | cascade delete |

### Friendship

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | |
| initiatorId | FK → User | |
| receiverId | FK → User | |
| status | Enum (PENDING, ACCEPTED, BLOCKED) | défaut : PENDING |
| createdAt | DateTime | |

### Message

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | |
| content | String | |
| senderId | FK → User | |
| receiverId | Integer | |
| sentAt | DateTime | |

### Match

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | |
| textSnippet | String | texte à taper |
| startedAt | DateTime | |
| endedAt | DateTime nullable | null si en cours |
| status | Enum (WAITING, IN_PROGRESS, FINISHED, CANCELLED) | |

### Match result

| Champ | Type | Notes |
|---|---|---|
| id | Integer PK | |
| matchId | FK → Match | |
| userId | FK → User | |
| wpm | Float nullable | calculé **côté serveur uniquement** |
| accuracy | Float nullable | calculé **côté serveur uniquement** |
| position | Integer nullable | classement final |
| finishedAt | DateTime nullable | |