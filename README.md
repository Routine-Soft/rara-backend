# Rara — Backend (API)

REST API for **Rara**, the church app of Igreja Comunhão Rara Rio. It serves the mobile app ([`raraapp`](../raraapp), Flutter) with members and teams, churches, small groups, local media, the "Avançai" lesson track, spiritual gifts test, inner healing ("Cura da alma") appointments and tithes and offerings with online payment.

![Node](https://img.shields.io/badge/node-26.13.1-339933?logo=node.js&logoColor=white)
![Fastify](https://img.shields.io/badge/fastify-5-000000?logo=fastify)
![MongoDB](https://img.shields.io/badge/mongodb-mongoose-47A248?logo=mongodb&logoColor=white)
![License](https://img.shields.io/badge/license-private-lightgrey)

## Demo

- **API (production):** https://rara.cestsegtrabalho.com.br/api
- **Website** (privacy policy and terms of use): https://rara.cestsegtrabalho.com.br

## Features

- **Authentication:** email/password (argon2 + JWT with refresh token) and Google sign-in.
- **Users and roles:** `super_admin`, `pastor`, `secretaria_igreja` (church secretary), `secretaria_cura` (healing secretary), `tesouraria` (treasury), `tesouraria_equipe` (treasury team), `leader` and `coleader`. Almost everything is filtered by the user's church.
- **Churches** and **small groups** (`christiangroup`), with teams.
- **Local media:** church media links and content.
- **Avançai lesson track:** lessons, answers and progress per member, with facilitators.
- **Spiritual gifts test:** questions and results.
- **Inner healing ("Cura da alma"):** requests, status, cancellation and summary for the secretary.
- **Tithes and offerings:** contributions, Mercado Pago checkout and webhook, treasury report and encrypted payment settings per church.

## Tech stack

| Area | Technology |
|---|---|
| Runtime | Node.js 26 (ES modules) |
| Framework | Fastify 5 + `@fastify/cors` |
| Database | MongoDB Atlas + Mongoose |
| Auth | argon2, jsonwebtoken, google-auth-library |
| Payments | Mercado Pago (REST API) |

## Prerequisites

- **Node.js 26.13.1** (see `.nvmrc`; with nvm, run `nvm use`)
- **npm**
- Access to a **MongoDB Atlas** cluster

## Installation

```bash
git clone <repository-url> rara-backend
cd rara-backend
nvm use
npm install
```

Create a `.env` file in the project root (see the next section) and start the server:

```bash
npm start
```

The API runs at `http://localhost:8081/api` (or on the port set in `PORT`).

> ⚠️ **Warning:** use a test database in your `.env` whenever possible.

## Configuration (environment variables)

Never commit the `.env` file. Use placeholder values only in documentation.

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | HTTP port (default `8081`) |
| `MONGODB_USERNAME` / `MONGODB_PASSWORD` | Yes | MongoDB Atlas credentials |
| `JWT_SECRET` | Yes | Secret used to sign the tokens |
| `GOOGLE_CLIENT_IDS` | No | Allowed Google client IDs (comma separated: Android, iOS, web) |
| `SETTINGS_ENCRYPTION_KEY` | Yes | Key that encrypts each church's payment settings |
| `PUBLIC_API_URL` | No | Public API URL (Mercado Pago webhook) |

## Usage

| Command | Description |
|---|---|
| `npm start` | Starts the API with nodemon |

Every route lives under `/api` and returns `{ "success": true, "data": {}, "message": "..." }`. Send the token as `Authorization: Bearer <token>`.

### Main routes

| Area | Routes |
|---|---|
| Users | `POST /users`, `POST /users/login`, `POST /users/google`, `POST /users/refresh`, `POST /users/logout`, `PATCH /users/:id/roles` |
| Churches | `/churchs` |
| Small groups | `/christiangroup` |
| Local media | `/midialocal` |
| Lessons | `/lessons`, `POST /lessons/:lessonId/submit`, `/lesson-progresses`, `GET /lesson-progresses/me` |
| Gifts test | `GET /gift-tests`, `POST /gift-tests/:key/submit` |
| Inner healing | `/cura`, `GET /cura/me`, `GET /cura/summary`, `PATCH /cura/:id/status` |
| Tithes and offerings | `/dizimo-oferta`, `POST /dizimo-oferta/checkout`, `POST /dizimo-oferta/webhook`, `GET /dizimo-oferta/report` |
| Payment settings | `GET /payment-settings`, `PUT /payment-settings/:churchId` |

## Folder structure

This project is organized **by layer** (not by module):

```
rara-backend/
├── index.js              # Fastify setup and route registration
├── site/                 # Static website (home, privacy policy, terms of use)
└── src/
    ├── database/         # MongoDB connection
    ├── models/           # Mongoose models
    ├── dtos/             # Input validation
    ├── services/         # Business rules (includes Mercado Pago)
    ├── controllers/      # Request handlers
    ├── routes/           # Routes + auth middleware
    ├── data/             # Static data (gifts test questions)
    └── errors/           # AppError(message, status)
```

## Deployment

- Runs in a **Docker** container on an **OVH VPS**, behind **Caddy** (HTTPS).
- `/api/*` goes to the container; the other paths serve the `site/` folder directly, so a `git pull` already publishes the website.
- The server has its own `.env`. After pushing to `main`, update the server:

```bash
~/atualizar.sh rara
```

## Contributing

1. Create a branch from `main`: `feature/<name>` (or `fix/<name>`).
2. Keep the layer structure: model → dto → service → controller → routes, with business rules in the service.
3. When a model changes, update the matching class in the app (`raraapp/lib/api/`).
4. Write commit messages in Portuguese and open a pull request to `main`.

## License and author

**Private and proprietary.** All rights reserved. Copying, distribution or use without authorization is not allowed.

Developed by **Stanley Andrade**.
