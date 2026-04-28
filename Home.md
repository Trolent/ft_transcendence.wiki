> ⚠️ Ceci est un guide de référence pour l'équipe. Merci de le mettre à jour régulièrement et de s'y référer en cas de doute.

## Description

Multiplayer web real-time typing game.

## Features

- **Auth** — Register/Login classique (JWT) + OAuth (Google, GitHub, 42)
- **Profile** — Avatar, username, langue (EN/FR/ES), statistiques
- **Game** — Course multijoueur en temps réel avec validation anti-triche côté serveur
- **Leaderboard** — Classement global par WPM moyen, paginé
- **Friends** — Demandes, acceptation, blocage
- **Chat** — Messagerie en temps réel (MP)
- **Internationalisation** — Interface disponible en EN, FR, ES via `react-i18next`

## Stack

| Couche | Technologie |
|---|---|
| Frontend | React + Vite + TypeScript + Tailwind CSS |
| Backend | NestJS (Node.js) |
| Temps réel | Socket.io (WebSockets) |
| Base de données | PostgreSQL + Prisma ORM |
| Auth | JWT + OAuth 2.0 (Google, GitHub, 42) via Passport.js |
| Infrastructure | Docker Compose + Nginx (reverse proxy) |