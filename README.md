[README (2).md](https://github.com/user-attachments/files/36049179/README.2.md)
# MyClassroom.AI

> **An AI-powered digital classroom for teaching, learning, assessment, and examination management.**

> **Live Demo:** [https://my-classroom-ai.vercel.app/](https://my-classroom-ai.vercel.app/)

MyClassroom.AI is a React and TypeScript web application that brings classroom collaboration and AI-assisted learning tools into one interface. It provides separate student, teacher, and invigilator experiences, with features for creating learning material, managing classes and assignments, conducting tests, resolving academic doubts, and monitoring live examination sessions.

The application uses **Google Gemini** through a server-side Express API for selected generation, evaluation, tutoring, career-guidance, and proctoring tasks. **Socket.IO** provides real-time communication between examination participants and invigilators.

> **Project status:** This repository contains a working application prototype with demo users and in-memory application data. It should not be treated as a production-ready learning management system without implementing persistent storage, real authentication, authorization, and the security controls described in [Limitations and production considerations](#limitations-and-production-considerations).

---

## Contents

- [Live Demo](#live-demo)
- [Highlights](#highlights)
- [User roles](#user-roles)
- [Application modules](#application-modules)
- [System architecture](#system-architecture)
- [Application flowcharts](#application-flowcharts)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment configuration](#environment-configuration)
- [Running and building](#running-and-building)
- [AI service API](#ai-service-api)
- [Real-time examination events](#real-time-examination-events)
- [Core data models](#core-data-models)
- [Deployment](#deployment)
- [Limitations and production considerations](#limitations-and-production-considerations)
- [Future enhancements](#future-enhancements)
- [Contributing](#contributing)

## Live Demo

The deployed application is available at: **[MyClassroom.AI — Live Application](https://my-classroom-ai.vercel.app/)**.

The live URL is provided by the project owner. Deployment behavior may depend on the environment variables and backend services configured in the hosting environment.

## Highlights

- **AI-assisted content creation:** Generate educational video scripts, ebooks, notes, and presentation content.
- **Assessment creation:** Generate tests and assignments from a topic, with question types, difficulty, marks, explanations, and model answers.
- **Classroom management:** Organize classes, invite students, manage class rosters, and coordinate learning activities.
- **Assignment workflow:** Create and publish assignments, review submissions, and provide feedback.
- **AI doubt resolution:** Submit academic questions and receive structured explanations and suggested follow-up questions.
- **Personalized learning:** Generate a structured learning schedule based on a student's learning goal.
- **Examination experience:** Provide an examination portal and a dedicated invigilator interface.
- **AI-assisted proctoring:** Analyze submitted webcam frames for possible examination-integrity events.
- **Live invigilation:** Send student session updates and webcam frames to connected invigilators using Socket.IO.
- **Learning library:** Save generated learning resources and browse library content.
- **Progress and collaboration:** View analytics, manage profiles, and use social/friend features.
- **Career guidance and virtual lab area:** Provide additional learning-oriented experiences from the main application.

## User roles

The role definitions in `types.ts` include:

| Role | Intended experience |
|---|---|
| `STUDENT` | Access learning resources, ask doubts, follow learning paths, participate in classes, submit work, and take tests. |
| `TEACHER` | Manage classrooms, create assessments and assignments, review student work, and monitor class activity. |
| `PARENT` | Reserved role in the shared role model; a complete parent workflow is not established by the current implementation. |
| `ADMIN` | Used by the examination portal's guest flow in the current application. |
| `INVIGILATOR` | Access the invigilator dashboard and monitor active examination sessions. |

The standard student and teacher login paths currently select predefined demo users. The login UI should therefore be understood as a prototype flow, not as verified account authentication.

## Application modules

The main application view is selected in `App.tsx` using the `AppView` enum from `types.ts`.

| Module | Purpose |
|---|---|
| Dashboard | Role-aware starting page with quick actions and activity information. |
| Video Studio | Creates an AI-generated educational video script and can request a generated video preview. |
| Ebook Creator | Generates educational ebook content. |
| Smart Notes | Generates structured study notes. |
| AI PPT Creator | Generates presentation topics, slides, bullet points, and speaker notes. |
| Test Management | Creates and manages tests, including live test configuration and results workflows. |
| Examination Center | Provides the student-facing examination experience. |
| Doubt Tutor | Sends academic questions to the AI doubt-resolution service. |
| Learning Path Builder | Creates a multi-day learning plan for a specified goal. |
| Classroom Manager | Manages classrooms, rosters, class assignments, and related test information. |
| Library | Stores and displays generated learning resources. |
| Assignment Manager | Supports assignment creation, submission review, grading/feedback workflows, and class reporting. |
| Social Manager | Provides friend and library-sharing related UI. |
| Profile Manager | Displays and updates profile information and preferences. |
| Analytics Dashboard | Displays class and assessment analytics UI. |
| Career Path | Requests AI-generated career guidance based on interests. |
| Virtual Lab | Additional learning experience exposed from the main application. |
| Invigilator Dashboard | Displays live student examination sessions and invigilation information. |
| Judge Controls | Demo/testing controls exposed in the application for presentation and evaluation scenarios. |

Some screens are supported by initial mock data in `App.tsx`. Data shown in the prototype should not be assumed to come from a persistent database.

## System architecture

The project follows a frontend-plus-server architecture:

1. The **React frontend** renders the user interface and maintains the current application state.
2. Feature components call helper functions in `services/gemini.ts` when an AI operation is required.
3. The **Express server** exposes `/api` endpoints and calls the Google GenAI SDK using a server-side API key.
4. The server returns generated or analyzed data to the frontend as JSON.
5. The **Socket.IO server**, attached to the same HTTP server, broadcasts live examination session events to invigilators.

```mermaid
flowchart TD
    U[Student / Teacher / Invigilator] --> UI[React + TypeScript UI]
    UI --> STATE[Application state and feature components]
    STATE --> SVC[services/gemini.ts API helpers]
    SVC --> API[Express REST API]
    API --> GEM[Google Gemini API]
    GEM --> API
    API --> SVC
    SVC --> UI
    UI <--> SOCK[Socket.IO client]
    SOCK <--> REAL[Socket.IO server]
    REAL --> SESS[In-memory examination sessions]
    REAL --> INV[Invigilator dashboard]
    API --> STATIC[Vite development middleware / production static files]
```

### Architecture responsibilities

| Layer | Main files | Responsibility |
|---|---|---|
| UI entry point | `index.html`, `index.tsx` | Provides the HTML root and mounts the React application. |
| Application shell | `App.tsx` | Handles view selection, demo login flows, shared state, notifications, and feature composition. |
| Feature UI | `components/*.tsx` | Implements individual screens and user workflows. |
| Shared contracts | `types.ts` | Defines roles, views, classrooms, assignments, tests, questions, submissions, and session types. |
| AI client helpers | `services/gemini.ts` | Calls backend endpoints and provides fallback responses for selected operations. |
| Backend | `server.ts` | Hosts Express endpoints, calls Gemini, manages Socket.IO events, and serves the app. |
| Build configuration | `vite.config.ts`, `tsconfig.json` | Configures the frontend development/build environment and TypeScript. |

## Application flowcharts

### 1. General user journey

```mermaid
flowchart TD
    A([Open MyClassroom.AI]) --> B{Choose an entry point}
    B -->|Student / Teacher| C[Demo role login]
    B -->|Take an exam| D[Exam portal login]
    B -->|Invigilator| E[Invigilator login]
    C --> F[Role-aware dashboard]
    F --> G{Choose a module}
    G --> H[Learning content generators]
    G --> I[Classrooms and assignments]
    G --> J[Tests and examinations]
    G --> K[Doubt tutor / learning path]
    G --> L[Library / analytics / profile]
    D --> M[Examination center]
    E --> N[Invigilator dashboard]
```

### 2. AI content-generation request

```mermaid
sequenceDiagram
    actor User
    participant UI as React feature component
    participant Helper as services/gemini.ts
    participant Server as Express API
    participant Gemini as Google Gemini

    User->>UI: Enter topic and generation options
    UI->>Helper: Call generation helper
    Helper->>Server: POST /api/gemini/... with JSON
    Server->>Gemini: Send prompt and response schema
    Gemini-->>Server: Generated response
    Server-->>Helper: JSON result
    Helper-->>UI: Typed result
    UI-->>User: Display generated content
```

If an AI request fails, several frontend helpers return fallback/demo content so that the interface can remain usable. A fallback response is not proof that Gemini successfully generated the result.

### 3. Examination and invigilation flow

```mermaid
flowchart TD
    A[Student enters exam portal] --> B[Exam portal flow selects an exam]
    B --> C[Examination Center]
    C --> D[Student examination session]
    D --> E[Webcam frame / violation information]
    E --> F[POST /api/gemini/proctoring]
    F --> G[Gemini frame analysis]
    G --> H{Analysis action}
    H -->|NONE| I[Continue examination]
    H -->|WARNING| J[Show warning / update violation state]
    H -->|CRITICAL_VIOLATION| K[Record serious violation]
    H -->|TERMINATE_EXAM| L[Terminate flow if handled by client]
    I --> M[Socket.IO session updates]
    J --> M
    K --> M
    M --> N[Invigilator dashboard receives live update]
    N --> O{Invigilator action}
    O -->|Monitor| P[Continue monitoring]
    O -->|Kick| Q[POST /api/invigilator/kick]
    Q --> R[Emit student_kicked to student socket]
```

The proctoring endpoint returns an action classification. The frontend is responsible for how that result affects the examination UI. Webcam analysis is an AI-assisted signal and should not be treated as a definitive or fully reliable determination of misconduct.

### 4. Assignment and assessment lifecycle (conceptual view)

```mermaid
flowchart TD
    A[Teacher creates assignment or test] --> B{Creation method}
    B -->|AI-assisted| C[Generate questions through Gemini]
    B -->|Manual| D[Teacher writes questions]
    C --> E[Review and configure]
    D --> E
    E --> F[Publish / make available]
    F --> G[Student attempts assessment]
    G --> H[Student submits answers]
    H --> I[Teacher or evaluation workflow reviews submission]
    I --> J[Score and feedback]
    J --> K[Results / returned feedback]
```

This diagram describes the intended workflow represented by the application modules and data types. Exact persistence and automation behavior may vary by screen; the current project does not include a database-backed workflow.

## Technology stack

| Technology | Usage in this repository |
|---|---|
| React 19 | Component-based user interface. |
| TypeScript | Typed application state, feature contracts, and server code. |
| Vite 6 | Frontend development server and production bundling. |
| Node.js | Runtime for the Express backend. |
| Express 5 | REST API and static-file serving. |
| Google GenAI SDK (`@google/genai`) | Server-side access to Gemini models and video generation. |
| Socket.IO | Real-time examination and invigilator communication. |
| Tailwind CSS CDN | Utility-first styling loaded from the HTML page. |
| Lucide React | Interface icons. |
| React Markdown | Rendering generated Markdown content. |
| Motion | UI animation support. |
| jsPDF | PDF generation support in the frontend dependencies. |
| canvas-confetti | Confetti effects in the interface. |

## Project structure

```text
MyClassroom.AI/
├── components/
│   ├── AnalyticsDashboard.tsx
│   ├── AssignmentManager.tsx
│   ├── ClassroomManager.tsx
│   ├── Dashboard.tsx
│   ├── DoubtTutor.tsx
│   ├── EbookGenerator.tsx
│   ├── ExamPortalLogin.tsx
│   ├── ExaminationCenter.tsx
│   ├── InvigilatorDashboard.tsx
│   ├── InvigilatorLogin.tsx
│   ├── JudgeControls.tsx
│   ├── LearningPathBuilder.tsx
│   ├── Library.tsx
│   ├── NotesGenerator.tsx
│   ├── OnboardingTour.tsx
│   ├── PPTGenerator.tsx
│   ├── ProfileManager.tsx
│   ├── Sidebar.tsx
│   ├── SocialManager.tsx
│   ├── TestGenerator.tsx
│   ├── TestManager.tsx
│   ├── VideoGenerator.tsx
│   └── ...
├── services/
│   └── gemini.ts
├── App.tsx
├── constants.ts
├── index.css
├── index.html
├── index.tsx
├── server.ts
├── types.ts
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── vercel.json
```

### Important files

- `App.tsx`: Main application shell. It composes feature components, handles view transitions, and stores prototype data in React state.
- `types.ts`: Shared TypeScript interfaces and enums. Read this file when changing the shape of a user, test, assignment, classroom, or session.
- `services/gemini.ts`: Frontend-facing API helper functions. Keep network calls and response typing consistent here.
- `server.ts`: Express and Socket.IO backend. Gemini API calls are made here rather than directly from feature components.
- `vite.config.ts`: Vite configuration, including the development port and environment loading.
- `vercel.json`: Contains a rewrite to `index.html` for frontend-style route fallback. It does not, by itself, configure the Express API or Socket.IO server for serverless deployment.

## Getting started

### Prerequisites

Install the following before running the project:

- **Node.js** (use a current LTS release)
- **npm** (included with Node.js)
- A **Google Gemini API key** for AI-powered backend features
- Git, if cloning the repository

Check your installed versions:

```bash
node --version
npm --version
```

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd MyClassroom.AI
```

If you have downloaded the project ZIP, extract it and open a terminal in the extracted project directory instead.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the Gemini API key

Create a file named `.env.local` in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Do not add quotation marks unless your environment requires them. Do not commit this file or expose the key in frontend code or public repositories.

The backend reads `GEMINI_API_KEY` (and has `API_KEY` as a fallback). The Vite configuration also loads `GEMINI_API_KEY` and defines it for the frontend build; see the security note below before deploying with a real secret.

### 4. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

The `dev` script runs `tsx server.ts`. The Express server starts Vite in middleware mode during development, so the frontend and API are served through the same local server.

## Environment configuration

| Variable | Required | Description |
|---|---:|---|
| `GEMINI_API_KEY` | For Gemini features | Google Gemini API key used by the backend AI client. |
| `API_KEY` | Optional fallback | Alternative key name checked by the backend if `GEMINI_API_KEY` is not set. |
| `PORT` | Not currently configurable | `server.ts` currently sets the port to `3000` in code. |
| `NODE_ENV` | Set by deployment environment | Determines whether the server uses Vite middleware or serves the production `dist` directory. |

**Important security note:** `vite.config.ts` currently injects the Gemini key into `process.env` definitions for the frontend bundle. A secret embedded in browser-delivered JavaScript is not secret. Before production deployment, remove the API-key definitions from the Vite `define` block and ensure all Gemini calls are made only by the server. Rotate the key if it has ever been committed or exposed publicly.

## Running and building

| Command | Purpose |
|---|---|
| `npm install` | Install project dependencies. |
| `npm run dev` | Run the Express server with Vite development middleware on port `3000`. |
| `npm run build` | Build the frontend with Vite and bundle `server.ts` into `dist/server.cjs`. |
| `npm start` | Run the built server using `node dist/server.cjs`. |
| `npm run preview` | Run Vite's preview server for the frontend build. |
| `npm run lint` | Run TypeScript type checking with `tsc --noEmit`. |

Build and type-check before deployment:

```bash
npm run lint
npm run build
npm start
```

The production Express server serves static assets from `dist` and uses the same port configured in `server.ts` (currently `3000`). Configure your hosting platform to route traffic to this long-running Node.js server if you need the REST API and Socket.IO functionality.

## AI service API

The frontend API helper functions in `services/gemini.ts` call the backend endpoints below. Requests use JSON, and successful responses are returned as JSON unless otherwise noted.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Basic server health check. |
| `POST` | `/api/gemini/generate-test` | Generate test questions and test settings from a topic, difficulty, and question count. |
| `POST` | `/api/gemini/video-script` | Generate an educational video script, chapters, summary, and anticipated questions. |
| `POST` | `/api/gemini/generate-notes` | Generate structured study notes. |
| `POST` | `/api/gemini/generate-ppt` | Generate presentation content and slides. |
| `POST` | `/api/gemini/generate-assignment` | Generate an assignment and questions. |
| `POST` | `/api/gemini/evaluate-submission` | Evaluate a submitted assignment response and produce scores/feedback. |
| `POST` | `/api/gemini/class-report` | Generate a class performance report. |
| `POST` | `/api/gemini/resolve-doubt` | Generate an academic explanation and related questions. |
| `POST` | `/api/gemini/learning-path` | Generate a multi-day learning schedule for a goal. |
| `POST` | `/api/gemini/career-path` | Generate career guidance in Markdown. |
| `POST` | `/api/gemini/proctoring` | Analyze a webcam frame and return a proctoring action. |
| `POST` | `/api/gemini/generate-veo` | Request an educational video using the configured Veo model. |

### Example: generate a test

```bash
curl -X POST http://localhost:3000/api/gemini/generate-test \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Photosynthesis",
    "difficulty": "Medium",
    "count": 5
  }'
```

### Example: resolve a doubt

```bash
curl -X POST http://localhost:3000/api/gemini/resolve-doubt \
  -H "Content-Type: application/json" \
  -d '{
    "doubt": "Why do plants need sunlight?",
    "context": "Biology"
  }'
```

The exact response structure for each endpoint is defined in `server.ts`. When changing an endpoint, update its frontend helper and TypeScript return type in `services/gemini.ts` as well.

### Error handling

The server generally responds with a non-success HTTP status and a JSON error message when a generation operation fails. Some frontend helpers catch request errors and return fallback content. For debugging, inspect the browser console and the terminal running `npm run dev`.

## Real-time examination events

Socket.IO is initialized in `server.ts` and shares the Express HTTP server.

| Event | Direction | Purpose |
|---|---|---|
| `join_as_invigilator` | Invigilator client → server | Joins the invigilator room and requests the current active-session snapshot. |
| `initial_state` | Server → invigilator client | Sends the current in-memory student sessions. |
| `student_joined` | Student client → server; server → invigilators | Registers a student session and broadcasts it to invigilators. |
| `violation_updated` | Student client → server | Updates the session's violation count and latest violation text. |
| `session_updated` | Server → invigilators | Broadcasts an updated student session. |
| `stream_frame` | Student client → server | Sends a webcam frame for live invigilator viewing. |
| `student_frame` | Server → invigilators | Forwards the received frame to the invigilator room. |
| `student_kicked` | Server → student client | Notifies a student that an invigilator has removed them from the session. |
| `disconnect` | Socket lifecycle | Marks a connected student session as disconnected or removes an invigilator socket from the in-memory set. |

The server currently stores active sessions in a JavaScript `Map` and invigilator socket IDs in a `Set`. These are process-memory structures: they are cleared when the server restarts and are not shared between multiple server instances.

## Core data models

Shared data contracts are defined in `types.ts`. Important types include:

- **`User` / `UserRole`** — identity fields, role, preferences, profile, and friend IDs.
- **`Classroom`** — classroom name, subject, teacher ID, student IDs, join code, and optional invite settings.
- **`Assignment`** — assignment metadata, questions, publication status, due date, and submissions.
- **`AssignmentSubmission`** — student answers, timestamps, score, feedback, grading status, and query/comment fields.
- **`Question` / `QuestionType`** — question text, type, options, correct/model answer, explanation, difficulty, and marks.
- **`TestData` / `TestSettings`** — test metadata, questions, access code, lifecycle status, and examination settings.
- **`TestResult`** — student answers, score, completion status, and optional violation information.
- **`LibraryItem` / `ContentType`** — saved generated learning content and library metadata.
- **`StudentSession`** — live exam session state, status, violation count, and socket ID.

Prefer reusing these types when implementing new components or API functions instead of introducing duplicate object shapes.

## Deployment

The repository includes a `build` script that produces frontend assets in `dist` and bundles the Express server as `dist/server.cjs`.

### Node.js hosting

For a host that supports a persistent Node.js process:

1. Configure the project build command as `npm run build`.
2. Configure the start command as `npm start`.
3. Set `GEMINI_API_KEY` as a server-side environment variable in the hosting dashboard.
4. Ensure the host forwards HTTP and WebSocket traffic to the Node.js process.
5. Configure the service to listen on the port expected by the platform. The current source hard-codes port `3000`; adapt it to `process.env.PORT` for platforms that assign a dynamic port.
6. Test the health endpoint, AI endpoints, and Socket.IO connection after deployment.

### Vercel configuration note

The included `vercel.json` rewrites all paths to `/index.html`, which is suitable for a basic single-page frontend fallback. It does **not** define serverless functions for the Express endpoints and does not provide a persistent Socket.IO server. Deploying only the Vite frontend to Vercel will therefore not automatically deploy the backend capabilities. Use a compatible persistent Node.js host for the current combined server, or separately redesign and deploy the API and real-time layer for a serverless architecture.

## Limitations and production considerations

Before using this project with real students or real examinations, address the following:

1. **Demo authentication:** Student and teacher login currently select predefined mock users. The OTP and Google login interactions shown in the UI are simulated; they are not a secure identity-provider integration.
2. **No database persistence:** Classrooms, assignments, tests, library items, results, and active sessions are primarily held in React state or server memory. A refresh or server restart can lose data.
3. **Authorization is required:** Add server-side authentication and role-based authorization to every protected endpoint and Socket.IO event. Hiding a UI control is not access control.
4. **Protect API credentials:** Do not expose Gemini credentials through Vite's client-side `define` configuration. Keep secrets exclusively on the server.
5. **Validate input:** Add request schemas, size limits appropriate to each endpoint, rate limits, and safe error handling.
6. **Secure real-time channels:** Restrict Socket.IO origins, authenticate sockets, validate room membership, and authorize every event. The current server uses permissive CORS settings.
7. **Protect student privacy:** Webcam frames and student records are sensitive. Define consent, retention, access, deletion, and audit policies before collecting real data.
8. **Human review for proctoring:** AI frame analysis can be inaccurate or biased. Do not use it as the sole basis for disciplinary decisions.
9. **Scale session management:** Move live session state to a shared store and configure a Socket.IO adapter if running multiple server instances.
10. **Production deployment:** Configure dynamic ports, HTTPS/WSS, monitoring, logging, backups, and deployment-specific routing.
11. **Testing:** Add unit, integration, API, and end-to-end tests for login, class management, assessment submission, grading, and invigilation.
12. **Model availability and cost:** Confirm that the configured Gemini and Veo model identifiers are available to your API project, and handle quotas, latency, and usage costs.

## Future enhancements

Potential next steps for evolving the prototype include:

- Add a persistent database for users, classrooms, assessments, submissions, results, and generated resources.
- Integrate real authentication (for example, a secure email verification flow or OAuth provider).
- Add backend role-based access control and audit logging.
- Build a parent portal and complete the currently reserved parent role.
- Add automated tests and CI checks for linting, build, and critical user flows.
- Improve accessibility, responsive behavior, and localization.
- Add observability for AI request latency, errors, token usage, and cost.
- Introduce background jobs for long-running media generation and reliable progress updates.
- Add secure file/object storage for generated media and student uploads.
- Establish documented privacy and consent controls for examination monitoring.

## Contributing

Contributions and improvements are welcome.

1. Create a feature branch.
2. Keep shared data contracts in `types.ts` and update all affected consumers when a type changes.
3. Keep Gemini calls on the server and expose typed frontend helpers through `services/gemini.ts`.
4. Run `npm run lint` and `npm run build` before opening a pull request.
5. Describe the feature, testing performed, and any required environment variables in the pull request.

## License

No license file is included in the supplied repository. Add a `LICENSE` file before distributing or reusing this project under an open-source license.

---

**Built with React, TypeScript, Express, Socket.IO, and Google Gemini.**
