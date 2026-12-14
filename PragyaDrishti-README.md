<div align="center">
  <h1>PragyaDrishti</h1>
  <p><strong>Campus Facility Intelligence &amp; Sustainability Decision Support</strong></p>
  <p>An AI-assisted command centre that brings campus resource usage, environmental indicators, operational risks, and financial context into one dashboard.</p>
  <p>
    <img src="https://img.shields.io/badge/BPUT%20Hackathon-Problem%20Statement%204-155e75?style=for-the-badge" alt="BPUT Hackathon Problem Statement 4" />
    <img src="https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-6-646cff?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Firebase-Auth-ffca28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase Authentication" />
  </p>
</div>

---

## Overview

**PragyaDrishti** is a campus facility intelligence prototype developed for **BPUT Hackathon – Problem Statement 4**. It demonstrates how campus administrators can use a consolidated digital dashboard to review resource consumption, environmental conditions, facility performance, potential anomalies, and operational costs.

Instead of viewing each area in isolation, the platform brings ten facility domains into one interface and combines dashboard indicators with historical views, built-in anomaly and forecasting logic, and AI-assisted recommendations.

> **Important – prototype data notice:** This repository currently uses simulated campus telemetry and generated demonstration records. The readings, alerts, trends, forecasts, sustainability scores, and financial figures are not measurements from deployed IoT sensors and must not be treated as official campus, regulatory, medical, or accounting data.

## The Problem We Address

Campus operations involve several connected responsibilities: managing electricity and water, handling waste, monitoring environmental conditions, maintaining equipment, and controlling operational expenditure. When information is spread across separate workflows, it can be difficult to spot patterns and decide which issue needs attention first.

PragyaDrishti demonstrates a unified approach to that challenge:

- **Centralised visibility:** bring key facility indicators together in a single command centre.
- **Earlier issue identification:** highlight unusual patterns and potential operational risks in the demo data.
- **Decision support:** present suggested actions and contextual explanations, rather than showing numbers alone.
- **Resource awareness:** connect sustainability indicators with an operational and financial view.

## Key Features

### 1. Ten Facility Monitoring Domains

The dashboard organises campus information into ten domains:

| Domain | What the dashboard represents |
|---|---|
| Energy | Electricity demand, consumption, solar generation, and grid usage |
| Water | Water consumption, flow indicators, conservation, and leak-related alerts |
| Waste | Waste generation, bin fill levels, diversion, and collection planning |
| Air Quality | Air-quality indicators, including PM2.5-oriented readings |
| Traffic | Campus vehicle movement, entries, exits, and congestion indicators |
| Parking | Parking occupancy, available spaces, and EV-bay indicators |
| Equipment | Equipment status, health indicators, and maintenance attention |
| Safety | Operational safety events and incident indicators |
| Emissions | Carbon-footprint and avoided-emission indicators |
| Climate & Environment | Temperature, humidity, heat index, and ambient conditions |

### 2. Multi-Campus Demonstration

The project includes four selectable campus profiles: **North, South, East, and West**. Each profile is generated with its own configuration so the dashboard can demonstrate how facility indicators may differ between campus locations.

### 3. Simulated Live and Historical Views

- A simulated-live mode refreshes demonstration values on a 15-second cycle and can be paused or resumed.
- A date selector lets users explore generated historical datasets.
- The historical archive includes campus selection and domain-level comparisons.
- Historical data can be exported as **CSV** or **JSON**.

The word *live* in the interface refers to the prototype's periodically refreshed simulation; it does not indicate a connection to physical sensors.

### 4. Anomaly Detection and Forecasting Logic

The codebase includes local analysis utilities for identifying energy and water anomalies against configured historical baselines, along with forecasting logic for selected facility indicators such as energy demand and waste-bin fill levels. These are prototype decision-support calculations operating on generated data; they are not trained predictive models validated against live campus operations.

### 5. AI-Assisted Facility Insights

The project provides two server-side AI pathways:

- **Facility insights:** a Gemini-powered endpoint can generate a domain-specific facility advisory. When the Gemini key is absent or the upstream service is unavailable, the server returns a local, rule-based diagnostic response.
- **Conversational copilot:** the chat interface sends prompts to the configured Hugging Face Inference Router model (`Abhi991/abhi-qwen-1.7b`). This pathway requires a Hugging Face token.

AI responses are intended to support demonstration and exploration. They should be reviewed by a responsible facility professional before any real-world action.

### 6. Operations and Financial Dashboard

The **Tally** area presents a Tally-style demonstration view of income, expenses, balances, purchases, payables/receivables, tax-related indicators, and operational cost categories. It also relates selected financial indicators to campus facility domains.

**Current integration boundary:** the figures are generated by the project's local simulation code. The repository does not currently contain a connection to an external Tally installation or live accounting database.

### 7. Authentication and Responsive Interface

- Firebase Authentication is used for email/password and Google sign-in.
- The current code restricts dashboard access to a single administrator identity configured in the authentication context.
- The interface includes desktop navigation and mobile navigation layouts.

## Application Walkthrough

A typical demonstration flow is:

1. Sign in with the administrator account configured for the Firebase project.
2. Open the command centre and choose one of the four campus profiles.
3. Select a facility domain to review its indicators, trends, and generated alerts.
4. Use the historical archive to compare dates and export demonstration data.
5. Ask the AI Copilot a facility-related question or request a domain-specific advisory.
6. Review the Tally-style operations dashboard to explore the relationship between facility activity and sample costs.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 6 |
| Styling and UI | Tailwind CSS 4, Lucide React, Motion |
| Backend | Node.js, Express 4, TypeScript (`tsx` for development) |
| AI integrations | Google Gemini API, Hugging Face Inference Router |
| Authentication | Firebase Authentication (Email/Password and Google provider) |
| Data and analysis | TypeScript-based telemetry simulation, anomaly utilities, and forecasting utilities |
| Build tools | Vite, esbuild, TypeScript |

## Architecture

```mermaid
flowchart TD
    U[Administrator] --> UI[React + TypeScript Dashboard]
    UI --> AUTH[Firebase Authentication]
    UI --> SIM[Campus Data Simulation Engine]
    SIM --> DOM[10 Facility Domains]
    DOM --> HIST[Historical Views and Exports]
    DOM --> INS[Facility Insight Request]
    UI --> CHAT[AI Copilot Chat]
    INS --> API[Express API Server]
    CHAT --> API
    API --> GEM[Gemini API]
    API --> HF[Hugging Face Inference Router]
    API --> FALLBACK[Local Diagnostic Fallback]
```

**Data flow at a glance:** the browser generates the prototype campus dataset through the local simulation modules. The React interface displays and analyses that data. AI requests are routed through the Express server so provider tokens remain server-side. The Gemini insight endpoint has a local fallback; the chat endpoint requires a valid Hugging Face token.

## Getting Started

### Prerequisites

- **Node.js 20 or later** (recommended)
- npm (included with Node.js) or Bun
- A Firebase project with the required Authentication providers enabled
- Optional: a Google Gemini API key and a Hugging Face access token for the AI features

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

Replace the placeholders with your repository URL and the directory created by Git.

### 2. Install dependencies

Using npm:

```bash
npm install
```

Or using Bun:

```bash
bun install
```

### 3. Configure environment variables

Create a local `.env` file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Add the provider credentials you intend to use:

```env
# Optional: enables Gemini-backed facility insights
GEMINI_API_KEY=your_gemini_api_key

# Required for the Hugging Face-backed chat endpoint
HF_TOKEN=your_hugging_face_access_token

# Present in the example configuration; not currently read by the app runtime
APP_URL=http://localhost:3000
```

| Variable | Required? | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Optional | Enables Gemini-generated facility insights. Without it, the insights endpoint uses the local diagnostic fallback. |
| `HF_TOKEN` | Required for chat | Authorises requests to the Hugging Face Inference Router used by the AI chat endpoint. The rest of the dashboard can start without it, but chat requests will fail until it is configured. |
| `APP_URL` | Not currently used by the runtime | Retained in `.env.example` for deployment-related configuration; the current server code does not read this variable. |

**Never commit your real `.env` file or provider tokens.** The repository's `.gitignore` excludes `.env` files while keeping `.env.example` available as a template.

### 4. Configure Firebase Authentication

The Firebase web configuration is currently defined in `src/firebase.ts`.

1. Create or select a Firebase project.
2. Register a web application and copy its Firebase web configuration into `src/firebase.ts`.
3. Enable **Email/Password** and **Google** in Firebase Authentication.
4. Update the single-administrator allowlist in `src/context/AuthContext.tsx` to the account you intend to use.
5. If you later enable Firestore data access, review and update `firestore.rules` for your own authorization model before deploying those rules.

The current application code initializes Firebase Authentication and the Firestore client. However, the current telemetry and Tally demonstration data are produced locally; Firestore reads and writes are not yet wired into the application data flow.

### 5. Run the development server

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

The development script starts the Express server and mounts Vite middleware for the frontend.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Express + Vite development server. |
| `npm run build` | Builds the frontend with Vite and bundles the production Express server with esbuild. |
| `npm start` | Starts the bundled production server. Run this after `npm run build`. |
| `npm run preview` | Runs Vite's frontend preview server. |
| `npm run lint` | Runs the TypeScript compiler in no-emit mode (`tsc --noEmit`). |
| `npm run clean` | Removes the generated `dist` directory and `server.js` output if present. |

### Production build

```bash
npm run lint
npm run build
npm start
```

The Express server listens on port **3000**. Configure your hosting platform to expose that port and provide the required environment variables through its secret-management settings.

## Backend API

| Method | Endpoint | Purpose | Configuration |
|---|---|---|---|
| `GET` | `/api/health` | Returns server status and whether the AI provider variables are configured. | No AI key required |
| `POST` | `/api/chat` | Sends a chat message to the configured Hugging Face model. | `HF_TOKEN` required |
| `POST` | `/api/gemini/insights` | Generates a facility advisory using Gemini, with a local diagnostic fallback. | `GEMINI_API_KEY` optional |

Example health check:

```bash
curl http://localhost:3000/api/health
```

Example chat request:

```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Suggest practical ways to reduce campus water consumption."}'
```

## Repository Structure

```text
.
├── public/                   # Static public assets
├── src/
│   ├── components/           # Dashboard, domain, copilot, history, and finance UI
│   ├── context/              # Authentication and shared sensor-data state
│   ├── data/                 # Campus telemetry and Tally-style demo datasets
│   ├── types/                # Shared type definitions
│   ├── utils/                # Anomaly detection and forecasting utilities
│   ├── firebase.ts           # Firebase client initialization
│   ├── App.tsx               # Main application composition and navigation
│   └── main.tsx              # React entry point
├── server.ts                 # Express server and AI API endpoints
├── firebase-blueprint.json  # Firestore data-model blueprint
├── firestore.rules           # Firestore security rules template
├── .env.example               # Environment-variable template
├── package.json               # Dependencies and scripts
├── tsconfig.json              # TypeScript configuration
└── vite.config.ts             # Vite configuration
```

## Current Scope and Limitations

PragyaDrishti is a hackathon prototype and should be evaluated within that scope:

1. **No physical sensor ingestion yet.** There is no current MQTT, device gateway, or hardware telemetry integration in this repository. The live-refresh experience is simulated.
2. **No operational database persistence yet.** Firebase Authentication is connected, and Firestore is initialized, but the application data flow currently uses local generated datasets rather than Firestore reads and writes.
3. **No live Tally integration.** The finance area is populated by local TypeScript simulation functions; it does not sync with Tally accounting software.
4. **Single-administrator access model.** The allowed administrator identity is hard-coded in the current authentication context. Replace this with a secure role-based authorization design before broader deployment.
5. **AI output requires human review.** Provider responses and local fallback diagnostics are advisory and may be incomplete or incorrect. They must not independently trigger facility operations.
6. **Not a compliance or safety instrument.** Demonstration indicators do not establish regulatory compliance, air-quality certification, medical safety, or accounting accuracy.

## Roadmap

Potential next steps for evolving the prototype into a deployable campus platform include:

- Connect real IoT sensors through a secured ingestion service or device gateway.
- Persist telemetry, alerts, maintenance events, and audit history in Firestore or another production database.
- Replace the single-admin allowlist with role-based access control for administrators, facility teams, and auditors.
- Integrate verified Tally data through an approved API or controlled import workflow.
- Validate anomaly thresholds and forecasting logic against real, labelled campus datasets.
- Add automated tests, deployment monitoring, and audit logging for production use.

## Security Notes

- Keep `GEMINI_API_KEY` and `HF_TOKEN` on the server; do not expose them in frontend code or commit them to Git.
- Configure Firebase Authentication providers, authorized domains, and security rules for your own project.
- Do not treat a Firebase web API key as an authorization mechanism. Protect application data through Firebase security rules and appropriate authentication/authorization checks.
- Review the administrator allowlist and Firestore rules before deploying a fork or making the application publicly accessible.

## Contributing

Contributions that improve usability, accessibility, data validation, test coverage, explainability, and secure integration are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Open a pull request with a clear summary and screenshots where relevant.

Please avoid committing secrets, real personal information, or actual campus operational records.

## License

No `LICENSE` file was present in the supplied project archive. Add a license before granting others explicit permission to use, modify, or redistribute this project.

---

<div align="center">
  <strong>PragyaDrishti</strong><br />
  <sub>Built as a BPUT Hackathon – Problem Statement 4 project.</sub>
</div>
