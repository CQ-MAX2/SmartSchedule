# SmartSchedule

An academic scheduling and course management platform with role-based dashboards (Students, Faculty, and Load Committee), real-time collaboration, AI-assisted scheduling, and a companion Flutter application.

**Live Demo:** https://smart-schedule-theta.vercel.app

---

## Features

- **Role-Based Dashboards**: Separate views for Students (`StudentHP.html`), Faculty (`FacultyHP.html`), and Load Committee (`LoadCommitteeHP.html`), plus authentication (`LoginReg.html`).
- **Course & Section Management**: Manage courses, sections, levels, external courses, and scheduling rules (`course-management.html`, `rules.html`, `external-courses.html`).
- **Electives & Irregular Students**: Handle student/faculty elective preferences (`faculty-electives.html`) and irregular student schedules (`irregulars.html`).
- **Real-Time Collaboration & Notifications**: Live collaboration powered by Yjs (`y-websocket`) and WebSockets, plus version history (`version-history.html`) and feedback (`feedback.html`).
- **AI & Document Processing**: Schedule validation/generation using Google Gemini (`@google/generative-ai`), PDF parsing (`pdf-parse`), and OCR (`tesseract.js`).
- **Cross-Platform Flutter App**: Companion mobile/desktop client in `smart_schedule/`.

---

## Tech Stack

- **Backend**: Node.js (≥ 18), Express 5, TypeScript, Mongoose / MongoDB, JWT, Nodemailer
- **Real-Time**: `ws`, `yjs`, `y-websocket`, `y-protocols`
- **Web Frontend**: HTML, CSS, Bootstrap, Vanilla JavaScript (served directly by Express)
- **Mobile / Cross-Platform**: Flutter (`smart_schedule/`, Dart SDK `^3.10.0`)
- **Deployment**: Vercel-ready (`vercel.json`, `api/[...path].ts`, see [VERCEL_DEPLOY.md](./VERCEL_DEPLOY.md))

---

## Project Structure

```text
SmartSchedule/
├── api/                    # Vercel serverless entrypoint ([...path].ts)
├── assets/                 # Frontend CSS, JS services, and vendor bundles
├── backend/
│   ├── src/
│   │   ├── app.ts          # Express app (API routes + static frontend)
│   │   ├── config/         # Environment & app configuration
│   │   ├── db/             # MongoDB connection & Mongoose models
│   │   ├── gemini/         # Gemini AI integration
│   │   ├── routes/         # REST API routes
│   │   ├── services/       # Scheduler & validation services
│   │   ├── collaboration-server.ts
│   │   └── websocket-server.ts
│   └── tsconfig.json
├── smart_schedule/         # Flutter application
├── *.html                  # Web pages (index.html, LoginReg.html, dashboards, etc.)
├── package.json
└── vercel.json
```

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18 and **npm**
- **MongoDB** (local instance or MongoDB Atlas connection URI)
- **Flutter SDK** (optional, only if running the `smart_schedule/` app)

### 1. Clone & Install

```bash
git clone https://github.com/CQ-MAX2/SmartSchedule.git
cd SmartSchedule
npm install
```

### 2. Environment Variables

Create a `.env` file in the project root:

```ini
PORT=4000
MONGODB_URI=mongodb://localhost:27017/SmartScheduleDB
JWT_SECRET=change_me
GEMINI_API_KEY=your_gemini_api_key
```

> Depending on your setup, you may also configure `MONGO_URI` or email credentials if using Nodemailer.

### 3. Run in Development

Start the main Express server (serves both `/api/*` and the web frontend):

```bash
npm run dev
```

Or run the main server together with the real-time collaboration server:

```bash
npm run dev:all
```

Available npm scripts:

| Script | Description |
| :--- | :--- |
| `npm run dev` | Run Express backend (`backend/src/app.ts`) with `nodemon` + `tsx` |
| `npm run dev:collab` | Run Yjs collaboration server (`backend/src/collaboration-server.ts`) |
| `npm run dev:ws` | Run WebSocket server (`backend/src/websocket-server.ts`) |
| `npm run dev:all` | Run `dev` and `dev:collab` concurrently |
| `npm run check` | Type-check TypeScript (`tsc --noEmit`) |
| `npm run build` | Compile TypeScript (`tsc -p backend/tsconfig.json`) |
| `npm start` | Run compiled production server (`node backend/dist/app.js`) |

Default server port: **`4000`** (`http://localhost:4000`).

---

## Running the Flutter App

```bash
cd smart_schedule
flutter pub get
flutter run
```

---

## Production & Deployment

Build and start locally:

```bash
npm run build
npm start
```

For deploying to Vercel, refer to [VERCEL_DEPLOY.md](./VERCEL_DEPLOY.md).

---

## Demo Credentials (for local testing)

- **sch@gmail.com** / **1234**
- **444200112@student.ksu.edu.sa** / **1234**
