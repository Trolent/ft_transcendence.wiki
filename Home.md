> ⚠️ Ce wiki est la référence fonctionnelle et technique du projet. Toute décision technique impactante doit y être documentée.

## Description

Jeu de frappe multijoueur en temps réel, avec backend NestJS, frontend React et infrastructure Docker.

## Nav

- [Developer guidelines](./Developer-guidelines.md) — conventions de code, règles d'équipe et workflow Git
- [API routes](./API-routes.md) — routes HTTP exposées et conventions d'API
- [Auth](./Auth.md) — flux d'authentification et sécurité
- [Data models](./Data-models.md) — modèles métiers et schéma de données
- [Design](./Design.md) — palette et documentation des composants UI

## Features

- **Auth** — inscription/connexion (JWT) + OAuth (Google, GitHub, 42)
- **Profil** — avatar, pseudo, langue (EN/FR/ES), statistiques
- **Jeu** — course multijoueur temps réel avec validation anti-triche côté serveur
- **Leaderboard** — classement global paginé (WPM moyen)
- **Social** — amis (demandes, acceptation, blocage) + messagerie privée
- **I18n** — interface localisée via `react-i18next`

## Stack

| Couche | Technologie |
|---|---|
| Frontend | React + Vite + TypeScript + Tailwind CSS |
| Backend | NestJS (Node.js) |
| Temps réel | Socket.IO (WebSockets) |
| Base de données | PostgreSQL + Prisma ORM |
| Auth | JWT + OAuth 2.0 (Passport.js) |
| Infra | Docker Compose + Nginx (reverse proxy) |
