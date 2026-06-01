> ⚠️ brouillon

> merci de garder le plan svp

- [ ] nettoyer et verifier les tables  de schema database (la column notes est peut-être pas utile ?)
- [ ] verifier les contributions individuelles
- [ ] nettoyer les commandes makefile (peut-être mettre que les plus importantes ? dans un code block ou garder tableau ?)
- [ ] pour instructions : Prerequisites, Getting started (dev), Production

*This project has been created as part of the 42 curriculum by akdovlet, axbaudri, jbergero, kpires, trolland.*
# Typerun
## Description

Multiplayer real-time typing game built for the 42 group project ft_transcendence: full-stack web application using React, NestJS, PostgreSQL, Tailwind CSS, and Docker.

## Features

* **Game:** singleplayer and multiplayer (2+ players), bots, matchmaking, anti-cheat
* **Friends:** send, accept, and decline friend requests; view friends list
* **Chat:** real-time direct messaging via WebSocket, with history and notifications
* **Leaderboard:** sortable and filterable rankings with pagination
* **Profile:** avatar, bio, statistics, achievements, match history
* **Settings:** change password, email, and default language
* **Status:** real-time status

## Technical Stack

Written in TypeScript.

* **Frontend:** Vite, React
* **Backend:** NestJS
* **ORM:** Prisma
* **Database:** PostgreSQL
* **Reverse proxy:** Nginx
* **Containerization:** Docker, Docker Compose

## Instructions
### Prerequisites

* Docker
* Docker Compose

### Quick Start

Copy `srcs/.env.example` to `srcs/.env` and fill in the values before running any make command.

#### Development

```
make dev
```

Go to [http://localhost:5173/](http://localhost:5173/)

#### Production

```

make hosts       # add typerun.io to /etc/hosts
make trust-cert  # trust the self-signed certificate
make             # build and start all containers
```

Go to ~[https://typerun.io/](https://typerun.io/)~ and accept the self-signed certificate.

### Commands
| **Command**     | **Description**                        |
|-----------------|----------------------------------------|
| make / make up  | Build and start in production mode     |
| make dev        | Start in development mode              |
| make down       | Stop all containers                    |
| make re         | Rebuild in production mode             |
| make redev      | Rebuild in development mode            |
| make seed       | Seed the database with sample data     |
| make seedstress | Seed with a large data sample          |
| make seedclean  | Remove seed data                       |
| make clean      | Clean build artifacts                  |
| make fclean     | Full clean                             |
| make logs       | Show container logs                    |
| make ps         | List container statuses                |
| make hosts      | Add 127.0.0.1 typerun.io to /etc/hosts |
| make trust-cert | Trust the self-signed certificate      |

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

## Database Schema
### User
| **Field**             | **Type**                        |
|-----------------------|---------------------------------|
| id                    | Integer PK                      |
| username              | String unique                   |
| email                 | String unique                   |
| passwordHash          | String?                         |
| avatarUrl             | String?                         |
| bio                   | String?                         |
| language              | Enum (EN, FR, ES)               |
| status                | Enum (ONLINE, IN_GAME, OFFLINE) |
| createdAt / updatedAt | DateTime                        |
### OAuthAccount
| **Field**  | **Type**   |
|------------|------------|
| id         | Integer PK |
| provider   |            |
| providerId |            |
| userId     | FK → User  |
### Achievement
| **Field**   | **Type**      |
|-------------|---------------|
| id          | Integer PK    |
| key         | String unique |
| label       | String        |
| description | String        |
| icon        | String?       |
### UserAchievement
| **Field**     | **Type**                          |
|---------------|-----------------------------------|
| id            | Integer PK                        |
| userId        | FK → User (cascade delete)        |
| achievementId | FK → Achievement (cascade delete) |
| unlockedAt    | DateTime                          |
### Friendship
| **Field**   | **Type**   |
|-------------|------------|
| id          | Integer PK |
| initiatorId | FK → User  |
| receiverId  | FK → User  |
| status      |            |
| createdAt   | DateTime   |
### Message
| **Field**  | **Type**                   |
|------------|----------------------------|
| id         | Integer PK                 |
| content    | String                     |
| senderId   | FK → User (cascade delete) |
| receiverId | FK → User (cascade delete) |
| sentAt     | DateTime                   |
### Match
| **Field**   | **Type**                                         |
|-------------|--------------------------------------------------|
| id          | Integer PK                                       |
| textSnippet | String                                           |
| startedAt   | DateTime                                         |
| endedAt     | DateTime?                                        |
| status      | Enum (WAITING, IN_PROGRESS, FINISHED, CANCELLED) |
### MatchResult
| **Field**  | **Type**                    |
|------------|-----------------------------|
| id         | Integer PK                  |
| matchId    | FK → Match (cascade delete) |
| userId     | FK → User (cascade delete)  |
| wpm        | Float?                      |
| accuracy   | Float?                      |
| nbPlayers  | Int?                        |
| nbBots     | Int?                        |
| position   | Int?                        |
| finishedAt | DateTime?                   |
## Individual Contributions

> Detailed breakdown of what each member did, what difficulties they faced
### axbaudri
* Settings page and API PATCH request
* Privacy and terms page content
* Footer
* UX testing

### akdovlet
* Game engine
* Game component design
* Bots with randomized WPM
* Multiplayer matchmaking and game logic
* Server-side anti-cheat

### jbergero
* Frontend bootstrap (React, Vite, Tailwind), design system, reusable components, layout, router setup
* Complete auth implementation on the frontend
* Profile page
* Achievements: full frontend implementation, backend fixes
* Status system: WebSocket frontend, backend fixes, context
* Chat: WebSocket frontend implementation, UI/UX
* GitHub: CI actions setup, PR reviews, merges, conflict resolution
* Miscellaneous backend fixes and small features
* DB migrations and schema edits

### kpires
* Backend bootstrap (NestJS), JWT authentication, throttle rate limit, and security (Helmet, CORS, npm patches)
* DB creation, Prisma setup with migrations and schema edits
* Core REST API endpoints: auth, users, friends, leaderboard, settings, and achievements (with auto-unlock)
* Complete OAuth 42 implementation with backup password support
* WebSocket backend implementation for chat, status, and base game backend (with WS hardening and reconnection)
* API documentation (Swagger UI and AsyncAPI viewer)
* Avatar upload integration via Cloudinary
* Docker environment setup (dev/prod) and shell deployment scripts
* Internationalization (i18n) setup and complete frontend translations (EN/FR/ES)
* Frontend UI/UX: responsive design fixes, navbar redesign, matrix rain home page, chat improvements, and blocking mobile devices on game pages
* Frontend features: Leaderboard redesign (accuracy, filters), Profile page (history table, pagination), and conditional settings UI
* GitHub: PR and issue reviews

### trolland
* Discord and GitHub bot setup
* Initial project setup
* DevOps: Docker
* Seed scripts
* Paginated search bar with filters
* Miscellaneous fixes
