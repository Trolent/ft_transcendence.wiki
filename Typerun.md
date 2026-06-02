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

make hosts       # add $DOMAIN to /etc/hosts
make trust-cert  # trust the self-signed certificate
make             # build and start all containers
```

The domain is set via `DOMAIN` in `srcs/.env`. Go to `https://$DOMAIN` and accept the self-signed certificate.

#### Cloud
```
make invade-the-web
```

Exposes the app publicly via Cloudflare Tunnel. The URL is set via `CLOUDFLARE_DOMAIN` in `srcs/.env`. Go to `https://$CLOUDFLARE_DOMAIN`.


### Commands
| **Command**            | **Description**                        |
|------------------------|----------------------------------------|
| make / make up         | Build and start in production mode     |
| make dev               | Start in development mode              |
| make invade-the-web    | Start in cloud mode                    |
| make down              | Stop all containers                    |
| make re                | Rebuild in production mode             |
| make re-dev            | Rebuild in development mode            |
| make re-invade-the-web | Rebuild in cloud mode                  |
| make seed              | Seed the database with sample data     |
| make seedstress        | Seed with a large data sample          |
| make seedclean         | Remove seed data                       |
| make clean             | Clean build artifacts                  |
| make fclean            | Full clean                             |
| make logs              | Show container logs                    |
| make ps                | List container statuses                |
| make hosts             | Add 127.0.0.1 $DOMAIN to /etc/hosts    |
| make trust-cert        | Trust the self-signed certificate      |

## Resources

make if/else structure in Typescript : https://stackoverflow.com/questions/38810843/how-can-i-write-an-else-if-structure-using-react-jsx-the-ternary-is-not-expr

Manage font size : https://tailwindcss.com/docs/font-size

## Project Management

Used tools for project management : Trello
The meetings took place in a Discord channel.

## Modules

### Web

| Module | Type | Points | Implementation | Contributors |
|--------|------|--------|----------------|--------------|
| Frontend Framework (React) | Minor | 1 | SPA with React, Vite, TypeScript, reusable components, routing and state management | jbergero |
| Backend Framework (NestJS) | Minor | 1 | REST API, authentication, validation, WebSocket gateways | kpires |
| Real-time Communication (WebSockets) | Major | 2 | Used for chat, matchmaking, and game synchronization | akdovlet, jbergero, kpires |
| User Interaction System | Major | 2 | Friends system, chat, profiles, presence system | jbergero, kpires |
| ORM (Prisma) | Minor | 1 | Type-safe database schema and migrations | kpires |
| Design System | Minor | 1 | Reusable UI components, design tokens, typography, icons | jbergero |
| Advanced Search | Minor | 1 | Paginated search with filters | trolland |

**Web subtotal: 9 points**

---

### Accessibility & Internationalization

| Module | Type | Points | Implementation | Contributors |
|--------|------|--------|----------------|--------------|
| Internationalization (EN/FR/ES) | Minor | 1 | Full i18n support across frontend and backend | kpires |
| Additional Browser Support | Minor | 1 | Tested on Chromium and Firefox browsers | Team |

**Accessibility & Internationalization subtotal: 2 points**

---

### User Management

| Module | Type | Points | Implementation | Contributors |
|--------|------|--------|----------------|--------------|
| Standard User Management | Major | 2 | Authentication, account settings, password management | kpires |
| OAuth 42 Authentication | Minor | 1 | OAuth 2.0 login with 42 provider | kpires |
| Game Statistics & Match History | Minor | 1 | WPM tracking, accuracy, match history | jbergero, kpires |

**User Management subtotal: 4 points**

---

### Gaming & Experience

| Module | Type | Points | Implementation | Contributors |
|--------|------|--------|----------------|--------------|
| Web-Based Game | Major | 2 | Real-time typing game with matchmaking | akdovlet |
| Multiplayer (>2 Players) | Major | 2 | Multi-user synchronized races | akdovlet |
| Gamification System | Minor | 1 | Achievement system and progression tracking | jbergero, kpires |
| Anti-Cheat System (Custom) | Minor | 1 | Server-side validation of game actions | akdovlet |
| Public Web Access via Cloudflare Tunnel | Minor | 1 | Securely exposes the application through a public domain with HTTPS without requiring port forwarding | trolland |

**Gaming & Experience subtotal: 7 points**

---

## Final Total

| Category | Points |
|----------|--------|
| Web | 9 |
| Accessibility & Internationalization | 2 |
| User Management | 4 |
| Gaming & Experience | 7 |

**TOTAL: 22 points**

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
* Frontend features: Leaderboard redesign , Profile page (history table), and conditional settings UI
* GitHub: PR and issue reviews

### trolland
* Discord and GitHub automation setup
* Initial project setup
* DevOps: Docker environment setup (dev/prod) and shell deployment scripts
* Cloudflare Tunnel integration for public access
* Database seed system
* Reusable paginated search bar with filters
* Miscellaneous fixes
* GitHub: PR and issue reviews
