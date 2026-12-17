# Raíces en Red

A collaborative web platform that connects **communities facing real environmental problems** with **early-career professionals** who want hands-on experience as volunteers, interns or trainees designing **Nature-based Solutions (NbS)**.

Master's thesis project (TFM) for the Master's in Web Sites and Applications Development, Universitat Oberta de Catalunya (UOC), completed in February 2026.

**Live demo:** https://raices-en-red.netlify.app/
**Demo accounts:** Community User: **user1c@gmail.com** Community password: **testtest** Professional User: **user1p@test.com** Professional password: **testtest** 

> The interface is in Spanish, because the target users are Spanish-speaking communities in Latin America.

## Screenshots

| Landing | Explore problems |
| --- | --- |
| ![Landing page](docs/screenshots/landing.png) | ![Explore problems with filters](docs/screenshots/explore-problems.png) |

| Sign up | NbS knowledge repository |
| --- | --- |
| ![Registration form](docs/screenshots/register.png) | ![NbS knowledge repository](docs/screenshots/repository.png) |

## The idea

Many communities have environmental problems (water, biodiversity, food security, habitat, climate risks) but no technical support. Many professionals in training need real projects to build experience. Raíces en Red puts both sides in contact in three steps:

1. **Explore:** browse real problems or search documented NbS techniques.
2. **Connect:** communities publish their challenges and professionals offer their skills.
3. **Transform:** when a community accepts a proposal, a "match" is created and they start working together.

## Features

**For communities**
- Register and log in with a community profile.
- Publish environmental problems with a description and a technical category.
- Review the proposals received from professionals and accept one (match).
- Personal dashboard that reflects the problems published.

**For professionals**
- Register and log in with a professional profile.
- Explore published problems with filters by priority groups and by technical category.
- View the full detail of a problem and send a proposal through a form.
- Personal dashboard with the proposals sent.

**Public area**
- Landing page that explains how the platform works.
- NbS knowledge repository with 8 technical categories (water and water management, biodiversity and regeneration, food security, habitat and public space, climate change mitigation, land management, community and governance, NbS tools and design), plus article list and article detail pages.

**Technical highlights**
- Role-based flows (community and professional) with route guards in the frontend.
- Token-based authentication (JSON Web Tokens) with password hashing (bcryptjs) and protected endpoints in the backend.
- REST API organized in routes, controllers, models and middleware.
- Environment-based configuration for local development and production.
- Mobile-first, responsive interface built with Angular Material and SCSS.
- Single-page app deployed on Netlify with redirect rules for client-side routing.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Angular 16, TypeScript, Angular Material and CDK, RxJS, SCSS |
| Backend | Node.js, Express 5, Mongoose 9, JSON Web Tokens, bcryptjs, dotenv, CORS |
| Database | MongoDB (MongoDB Atlas) |
| Design | Figma (wireframes, user flows and high-fidelity prototypes) |
| Deployment | Netlify (frontend), Render (backend), MongoDB Atlas (database) |
| Tools | Git and GitHub |

## Project structure

```
TFM-raices-en-red/
├── backend/
│   ├── package.json
│   └── src/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── server.js
├── frontend/
│   ├── angular.json
│   ├── package.json
│   └── src/
│       ├── app/
│       │   ├── components/   (landing, login, register, explore-problems,
│       │   │                  problem-detail, create-problem, send-proposal,
│       │   │                  manage-proposal, match-modal, dashboards,
│       │   │                  sbn-repository, sbn-articles-list,
│       │   │                  sbn-article-detail, navbar, footer)
│       │   ├── guards/
│       │   └── services/
│       ├── assets/
│       ├── environments/
│       └── styles/
├── docs/
│   └── screenshots/
└── README.md
```

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB database (a free MongoDB Atlas cluster works)

### 1. Clone the repository

```bash
git clone https://github.com/Dav-Rodriguez/TFM-raices-en-red.git
cd TFM-raices-en-red
```

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env     # then fill in your own values
npm start                # runs node src/server.js (use npm run dev for nodemon)
```

Environment variables (see `backend/.env.example`):

| Variable | Description |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string, including the database name |
| `JWT_SECRET` | Secret used to sign tokens |
| `PORT` | Port for the API (defaults to 3000) |

Allowed frontend origins (CORS) are listed in `backend/src/server.js`.

### 3. Frontend

```bash
cd frontend
npm install
npm start
```

The app runs at `http://localhost:4200`. Set the API URL in `frontend/src/environments/environment.ts`.

## What I built and learned

- Designed the information architecture, user flows and high-fidelity prototypes before writing code.
- Built the full stack alone: Angular frontend, REST API with Node.js and Express, and MongoDB data models.
- Solved a CORS issue between the Netlify frontend and the deployed API, and set up separate environments for development and production.
- Implemented role-based access with guards and a match flow between two types of users.

## Known limitations and next steps

- Automated tests are limited. Next step: add unit tests for the services and API tests for the main endpoints.
- Planned: notifications, profile editing and moderation tools.

## Author

**David Rodríguez**, junior full stack developer and architect, based in Quito, Ecuador.
[LinkedIn](linkedin.com/in/david-rodríguez-435917226) · [Portfolio](https://davrodriguez.notion.site/Portafolio-de-Desarrollo-Web-094ef8c9600a47099cff6db4c2eace53)
