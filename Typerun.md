> ⚠️ brouillon

> merci de garder le plan svp

- [ ] nettoyer et verifier les tables  de schema database (la column notes est peut-être pas utile ?)
- [ ] verifier les contributions individuelles
- [ ] nettoyer les commandes makefile (peut-être mettre que les plus importantes ? dans un code block ou garder tableau ?)
- [ ] pour instructions : Prerequisites, Getting started (dev), Production

*This project has been created as part of the 42 curriculum by akdovlet, axbaudri, jbergero, kpires,  trolland.*

# Typerun

## Description

> Goals and overview of the project.
> Description of the app

Multiplayer real-time typing game
for 42 group project transcendence

## Instructions

> Compilation, execution, installation instructions. Prerequesites. Step by step guide.

### Prerequisites

- Docker
- Docker compose

### Setup

1. clone repo
2. copy env file and fill up
3. generate ssl certification

### Quick start (production)

### Quick start (dev)

```bash
make
```

Dev mode
```bash
make dev
```


copy `srcs/.env.example` to `srcs/.env` and fill in the values before running any `make` command.

> peut-être lister tous les make !! ou seulement les plus importantes

| Command | Description |
|---|---|
| `make` / `make all` | Checks `.env`, updates `/etc/hosts`, then starts containers in production mode |
| `make up` | Builds and starts containers in production mode (detached) |
| `make dev` | Builds and starts containers in development mode + launches Prisma Studio |
| `make down` | Stops and removes containers |
| `make re` | Restarts in prod (`down` → `hosts` → `up`) |
| `make redev` | Restarts in dev (`down` → `dev`) |
| `make clean` | `down` + removes volumes and local images |
| `make fclean` | `clean` + `docker system prune` (removes everything: images, cache, volumes) |
| `make logs` | Streams container logs in production |
| `make ps` | Lists container status |
| `make hosts` | Adds `127.0.0.1 <DOMAIN>` to `/etc/hosts` if not already present |
| `make home` | Opens `https://<DOMAIN>` in the browser |
| `make prisma` | (Re)launches Prisma Studio on port `5555` inside the backend container |
| `make trust-cert` | Copies and installs the nginx self-signed SSL certificate into the system store |
| `make seed` | Seeds the database with sample data |
| `make seedstress` | Seeds the database with a large dataset (stress test) |
| `make seedclean` | Resets the database via `prisma migrate reset` |


## Ressources

> Docs, AI usage

- React docs link
- Vite docs link
- Typescript cheatsheet link
- React cheatsheet link
- Docker cheatsheet link
- Git cheatsheet link
- w3schools : https://www.w3schools.com/css/css_tooltip.asp
- tailwind documentation

### AI usage

- summarise documentation
- help fixing bug
- redact internal documentations
- repetitive tasks

## Technical stack

Made in Typescript

- Vite, ReactJS
- NestJS
- Prisma
- Nginx
- Docker et docker-compose
- Postgresql : why it was chosen?

## Features

>list of features, who worked on what, brief description of feature

- Game: singleplayer and multiplayer
- Friends: accept/decline requests, view list of friends
- Chat: real-time chat with history using websocket (+ notification)
- Leaderboard: sorting, filters
- Search
- Settings: change password, e-mail, set default language
- Status
- Profile : avatar, bio, statistics, achievements, XP, history 

## Modules

> List of chosen modules, Justification for each module choice (especially custom), how each module was implemented, who worked on what. Calcul points (major, minor)

- Use a frontend framework (React)
- Use a backend framework (NestJS)
- Allow users to interact with other users. (basic chat, profile, friends)
- Standard user management and authentication.
- Game statistics and match history
- Implement a complete web-based game where users can play against each
other.
- Advanced search
- A gamification system to reward users for their actions
- Multiplayer game (more than two players)
- Use an ORM for the database
- support for multiple languages (en, fr, es)
- Custom-made design system with reusable components, including a proper
color palette, typography, and icons (minimum: 10 reusable components).
- Support for additional browsers. (peut-être)
- Custom module: (peut-être)

## Database schema

>Visual representation of tables, key fields, data types

### User

| Field | Type | Notes |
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

| Field | Type | Notes |
|---|---|---|
| id | Integer PK | |
| provider | String |  |
| providerId | String | |
| userId | FK → User | cascade delete |


### Achievements

| Field | Type | Notes |
|---|---|---|
| | | |

### Friendship

| Field | Type | Notes |
|---|---|---|
| id | Integer PK | |
| initiatorId | FK → User | |
| receiverId | FK → User | |
| status | Enum (PENDING, ACCEPTED, BLOCKED) | default: PENDING |
| createdAt | DateTime | |

### Message

| Field | Type | Notes |
|---|---|---|
| id | Integer PK | |
| content | String | |
| senderId | FK → User | |
| receiverId | Integer | |
| sentAt | DateTime | |

### Match

| Field | Type | Notes |
|---|---|---|
| id | Integer PK | |
| textSnippet | String | |
| startedAt | DateTime | |
| endedAt | DateTime nullable | |
| status | Enum (WAITING, IN_PROGRESS, FINISHED, CANCELLED) | |

### Match result

| Field | Type | Notes |
|---|---|---|
| id | Integer PK | |
| matchId | FK → Match | |
| userId | FK → User | |
| wpm | Float nullable | calc on backend |
| accuracy | Float nullable | calc on backend |
| nbPlayers | Int nullable | total users+guests without bots, calc on backend |
| nbBots | Int nullable | |
| position | Integer nullable | final rank |
| finishedAt | DateTime nullable | |

## Individual contributions

>Detailed breakdown of what each member did, what difficulties they faced

### axbaudri

- settings: page, api patch request
- privacy and terms page content
- footer
- UX tester

### akdovlet

- game engine
- design game components
- bots with randomized wpm
- multiplayer matchmaking and logic
- server-side anti-cheat

### jbergero

- frontend : bootstrap frontend (react, vite, tailwind), design system, reusable components, layout, set up router
- complete auth implementation on frontend
- profile page
- achievements complete frontend implementation, fix on backend
- status system websocket frontend, fix on backend, context
- chat websocket implementation on frontend, UI/UX
- github: set up actions CI, review PR, merge and solve conflicts
- misc fixes and adding small features on backend
- migration db, edit scheme

### kpires

- bootstrap backend (nestjs)
- set up prisma
- websocket chat backend, status
- status backend
- github: review PR and issues
- OAUTH 42 complete implementation
- swagger, asyncAPI docs
- fix responsiveness issues on frontend

### trolland

- set up discord, github bots
- initial project setup
- devops : docker
- seed script
- paginated search bar (filters)
- misc fixes


