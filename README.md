# DoofPlus Web Application

![Vue](https://img.shields.io/badge/Vue-3-42b883?style=for-the-badge&logo=vuedotjs)
![PrimeVue](https://img.shields.io/badge/PrimeVue-5-41b883?style=for-the-badge)
![Pinia](https://img.shields.io/badge/Pinia-4-ffd859?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-8-646cff?style=for-the-badge&logo=vite)

Web Application of **DoofPlus**, the platform of IngesCompanyCC for pharmaceutical laboratories: quality documents, deviations and CAPA, batch release with electronic signature, manufacturing against approved master formulas and IoT monitoring of critical equipment.

The application integrates with the DoofPlus Platform (ASP.NET Core RESTful API) through axios. It follows a Domain-Driven Design (DDD) organization: each bounded context has its own `domain`, `application`, `infrastructure` and `presentation` layers. Shared API classes (`BaseApi`, `BaseEndpoint`) live in `src/shared`.

## 🚀 Run locally

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or later and npm.
- The DoofPlus Platform running locally (`dotnet run` in `IngesCompanyCC/doofplus-platform`), which listens on `http://localhost:5228`.

### Setup

```bash
npm install
npm run dev
```

`npm run dev` opens the app at `http://localhost:5173/` and calls the platform at `http://localhost:5228/api/v1` (`.env.development`). To use the deployed platform instead, run `npm run build` and `npm run preview`.

## 🔐 Demo access

Open https://ingescompanycc-frontend.web.app/sign-in, choose the environment and sign in with its demo account. The three accounts belong to the organization *Laboratorios Andinos* and use the same password and two-factor code.

| Environment | Role | Email |
|-------------|------|-------|
| QA/QC | María México · QA Specialist | `maria.mexico@andinos.com.pe` |
| Production | Alberto Valle · Production Supervisor | `alberto.valle@andinos.com.pe` |
| Administration | Carlos Medina · Laboratory Administrator | `carlos.medina@andinos.com.pe` |

- **Password:** `DoofPlus2026!`
- **Two-factor code:** `482106`

To try it with a new laboratory, create an organization in `/register`.

## 🧩 Bounded contexts and routes

| Bounded context | Folder | Routes |
|-----------------|--------|--------|
| Identity & Access Management | `src/iam` | `/sign-in`, `/sign-in/:environment` (credentials, two-factor code, not authorized), `/administration/users`, `/administration/users/invite` |
| Organization Management | `src/organizations` | `/register`, `/contact` (Contact us: inquiry form, invalid data, inquiry received), `/administration/overview`, `/<environment>/profile` |
| Subscriptions & Payments | `src/subscriptions` | `/administration/subscription` (declined payment, plan change review) |
| Manufacturing & Batch Management | `src/manufacturing` | `/production/overview`, `/production/orders`, `/production/orders/:code`, `/production/products`, `/production/batches`, `/production/batches/:code`, `/production/raw-materials` |
| IoT Monitoring | `src/monitoring` | `/production/iot`, `/production/equipment`, `/production/sensors/:code`, `/production/incidents`, `/production/batches/:code/iot` |
| Quality & Compliance | `src/quality` | `/qa/overview`, `/qa/indicators`, `/qa/documents`, `/qa/deviations`, `/qa/capa`, `/qa/batch-release`, `/qa/analytical-results`, `/qa/audits`, `/qa/regulatory-reports`, `/<environment>/audit-trail`, `/<environment>/tasks` |

`src/shared` has the base API and endpoint, the workspace and public layouts, the page header, the language switcher, the number and date formats and the navigation of each environment (`workspace-environments.js`). The route guard (`src/iam/infrastructure/authentication.guard.js`) sends users without a session to the sign-in of the environment and users of another environment back to their own.

## 🏗️ Architecture (DDD)

```text
src/<bounded-context>/
├── domain/model/     # Entities and commands (plain JavaScript classes)
├── application/      # Pinia store: state, business rules and use cases
├── infrastructure/   # <Context>Api over BaseApi, one BaseEndpoint per collection, assemblers
└── presentation/     # Views (.vue) with PrimeVue and the routes of the context
```

## 💡 Business rules implemented

- Two-factor code after the password; the environment is checked after the identity is verified.
- Separation of duties: the author of a document version cannot approve it; a CAPA owner cannot be its reviewer.
- A batch can only be created with a unique code and an approved master formula; operations are recorded in sequence and not while one is on hold.
- Equipment that is not fit for use, or whose sensors feed another batch in progress, cannot be associated with a batch. Acknowledging an IoT alert does not close it.
- An out-of-specification result requires a deviation; a deviation needs reviewed evidence before its risk assessment is submitted.
- Batch release requires the six readiness checks and the re-entered password of a user with the QA release privilege. Every change is recorded in the audit trail with its author.

## ⚙️ Environment variables

| File | Used by | API |
|------|---------|-----|
| `.env.development` | `npm run dev` | `http://localhost:5228/api/v1` (DoofPlus Platform running locally) |
| `.env.production` | `npm run build` | `https://doofplus-platform-aw.onrender.com/api/v1` (DoofPlus Platform on Render) |

Both files define `VITE_PLATFORM_API_URL`, one `VITE_<COLLECTION>_ENDPOINT_PATH` per collection, `VITE_LANDING_PAGE_URL` (legal links of the footer) and `VITE_PRIME_UI_LICENSE_KEY`. A new collection needs its endpoint path in **both** files.

## ☁️ Deployment

The Web Application is static and is published on **Firebase Hosting**; it calls the DoofPlus Platform deployed on Render (`IngesCompanyCC/doofplus-platform`).


### 1. Web Application on Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase use --add
```

Choose the Firebase project of the team and an alias; this creates `.firebaserc`, which is committed. Then build and deploy:

```bash
npm run build
firebase deploy --only hosting
```

`firebase.json` publishes the `dist` folder and rewrites every route to `index.html`, so links such as `/sign-in/qa` work when they are opened directly.

### 2. Landing Page

In the Landing Page repository (`doofplus-website`), set `WEB_APP_URL` to the Firebase URL and point the segment buttons to `/sign-in/qa`, `/sign-in/production` and `/register`.

## 📜 Scripts

| Script | What it does |
|--------|--------------|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build in `dist/` with `.env.production` |
| `npm run preview` | Serves the production build locally |

## 🛠️ Tech stack and conventions

- **Framework:** Vue 3 (`<script setup>`) with Vite.
- **UI library:** PrimeVue 5 with the Material preset and the DoofPlus teal, PrimeFlex and PrimeIcons.
- **State:** Pinia setup stores, one per bounded context.
- **i18n:** vue-i18n (English and Spanish); the language is remembered between visits.
- **HTTP:** axios through `BaseApi` and `BaseEndpoint`.
- **Backend:** DoofPlus Platform (ASP.NET Core 10) under `/api/v1`, with JWT authentication.
- **Version control:** GitFlow (`feature/<bounded-context>` → `develop` → `release` → `main`) and Conventional Commits.

## 👥 Team IngesCompanyCC

| Member | GitHub |
|--------|--------|
| Angulo Ramírez, Marcelo Martín | [Zock2005](https://github.com/Zock2005) |
| Cobades Zamora, Yhoshua Hebert | [YhoshuaCZ](https://github.com/YhoshuaCZ) |
| Rojas Ambicho, Nestor Daniel | [danRO-20](https://github.com/danRO-20) |
| Yarleque Ruiz, Cristina Marcela | [Cris06luna](https://github.com/Cris06luna) |
| Zavaleta Gutierrez, Rodolfo Martin | [gutierrezrodolfo360-bit](https://github.com/gutierrezrodolfo360-bit) |

UPC · Ingeniería de Software · 1ASI0730 Aplicaciones Web · 2026-20

