# EduQuest — Gamified Online Classroom & Assessment Platform

![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 4.2](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![MySQL / TiDB](https://img.shields.io/badge/MySQL%20%2F%20TiDB-Flyway-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?logo=docker&logoColor=white)

## 1. Project Overview & Objectives

**EduQuest** is a full-stack web application designed for **K–9 teachers, students, and administrators** that combines classroom management, learning materials, online assessments, live video meetings, and a virtual coin/reward store in one unified platform.

### Key Problems Solved
- **Fragmented classroom workflows:** Consolidates classroom rosters, study documents (external links or private uploaded files viewed in-app), assignments, grading, and live video sessions into a single workspace.
- **Assessment integrity & grading overhead:** Prevents answer leakage during active exam attempts, auto-grades single/multi-choice quizzes, supports teacher manual grading and optional Gemini AI essay grading, and exports formatted Excel gradebooks.
- **Student engagement:** Rewards completed assessments with virtual coins (`balance`) redeemable for UI themes, frames, badges, and animated avatars in the Gift Shop.

### Live Deployment
- **Live Demo (Frontend):** https://eduquest-bcd.pages.dev
- **Backend API:** https://eduquest-api-ysmy.onrender.com/api/v1
  > **Note:** The backend runs on Render's free tier and may take **~30–50 seconds** to cold-start on the first request after a period of inactivity.

---

## 2. Core Features

### Teacher (Classroom Owner)
- **Classroom & Roster Management:** Create classrooms with `AUTO`, `APPROVAL`, or `BLOCK` join modes; generate 7-character invite codes and ZXing QR codes; approve or reject pending join requests.
- **Document Hub (`LINK` & `FILE`):** Share external URLs or upload files up to 20 MB directly to private **Backblaze B2** storage (`.pdf`, images, Office docs, `.txt`), attach documents to multiple classrooms at once, and stream previews inline.
- **Question Bank & Contests:** Author `Quiz` (single/multi-choice) and `Essay` questions (`JOINED` JPA inheritance), bulk-create or extract draft questions from files via Gemini AI, assemble contests with custom ordering and per-question scores.
- **Task Scheduling & Grading:** Assign contests as timed classroom tasks (open/close windows, max attempts, coin rewards, shuffle, optional pause/resume); review submissions with auto-graded quizzes, manual essay scoring, one-click full-score or AI-assisted essay grading, and one-click finalize grading.
- **Leaderboards & Excel Export:** View classroom podium rankings (sorted by submission time or score) and export `.xlsx` gradebooks per task or across the entire classroom via Apache POI.
- **Classroom Meet (LiveKit WebRTC):** Start ephemeral live rooms (max 45 participants, zero DB persistence) with camera/mic, screen sharing, DataChannel live chat, non-duplicate in-memory attendance tracking, Excel attendance export, and automatic room closure on owner exit/disconnect.

### Student (Classroom Member)
- **Seamless Joining:** Join classes via invite code or QR link (`/join?code=...`) with clear pending-approval status.
- **In-App Learning & Exams:** Read uploaded PDFs/images/text directly inside the app; take timed exams with countdown timer, draft persistence, pause/resume (when enabled), and strict post-grading review of scores and explanations.
- **Gamified Rewards:** Earn coins from graded tasks and purchase/equip themes, avatar frames, badges, and animated avatars in the Gift Shop (protected against race conditions via pessimistic row locking).
- **Live Participation:** See pulsing `LIVE` badges on classrooms with active Meet sessions, join with camera/mic preview, chat live, and leave/rejoin freely without duplicating attendance.

### Administrator (`ADMIN`)
- **System-Wide Management:** Full CRUD, soft-delete visibility, and multi-filter search (`Specification`) across Users (including password reset & block/unblock, with safeguards preventing self/admin deletion), Classrooms, Contests, Documents, Tasks, Gifts, Purchases, and Classroom Joins.

---

## 3. Tech Stack & System Architecture

| Layer | Technologies |
| --- | --- |
| **Backend** | Java 21, Spring Boot 4.2.0, Spring Security, JJWT 0.12.6, Spring Data JPA (Hibernate), MapStruct 1.6.3, Lombok, Apache POI 5.3.0, ZXing 3.5.3 |
| **Database & Migrations** | MySQL / TiDB Cloud Serverless, Flyway (`V1`–`V6` schema, indexes, and seed migrations) |
| **External Services & SDKs** | LiveKit Server SDK 0.17.1 (WebRTC SFU), AWS SDK v2 S3 2.31.1 (Backblaze B2 private storage), Google API Client 2.7.0 (OAuth 2.0 ID token verification), Gemini REST API |
| **Frontend** | React 18, TypeScript 5.7, Vite 6.1, Tailwind CSS 3.4, Zustand 5.0, TanStack Query 5.66, Axios 1.7, `livekit-client`, SheetJS (`xlsx`), Lucide React |
| **Cloud Deployment** | Cloudflare Pages (Frontend), Render Web Service via multi-stage Docker (`eclipse-temurin:21-jdk/jre-alpine`), TiDB Cloud Serverless, Backblaze B2, LiveKit Cloud |

```mermaid
flowchart LR
    U["User Browser (Web / Mobile)"] --> CF["Cloudflare Pages (React + Vite SPA)"]
    CF -- "HTTPS REST API + JWT" --> R["Render Web Service (Spring Boot Docker)"]
    R -- "JDBC / TLS" --> DB["TiDB Cloud (Serverless MySQL)"]
    R -- "S3 API (Private Bucket Stream)" --> B2["Backblaze B2 Storage"]
    R -- "JWT & Room Management" --> LK["LiveKit Cloud (SFU)"]
    U <-- "WebRTC Audio/Video & DataChannel" --> LK
```

---

## 4. My Role & Engineering Transparency

- **Primary Ownership (Backend & System Design):** I designed and owned the backend architecture, relational database schema and Flyway migrations (`V1`–`V6`), Spring Data JPA `Specification` filtering, core REST APIs across all 15 controllers, business logic (exam lifecycle, auto/manual grading, soft-delete integrity, pessimistic locking for wallet/gift transactions), and JWT + role/ownership-based authorization.
- **Frontend Scope:** Frontend UI implementation was outside my primary backend engineering focus and was built with assistance to provide a complete end-to-end full-stack demonstration of the backend services.
- **AI-Assisted Integrations & Cloud Deployment:** Third-party integrations (Google OAuth 2.0 sign-in, persistent refresh-token auto-login flows, LiveKit Cloud WebRTC Meet, Backblaze B2 S3 streaming, Gemini AI helpers) and initial cloud deployment configurations (Docker, Render, Cloudflare Pages, SEO metadata) were accelerated using AI coding assistants. I performed hands-on configuration, debugging, environment secret externalization, CORS/security hardening, and end-to-end verification across local and production environments.

---

## 5. Database & API Highlights

### Core Schema & Migrations (`src/main/resources/db/migration/`)
- **16 JPA Entities:** `Users`, `RefreshToken`, `Classroom`, `Joins`, `Documents`, `Contain`, `Question` (`JOINED` table inheritance with `Quiz` and `Essay`), `Contest`, `Include`, `Task`, `ContestTurn`, `Answer`, `Gift`, `Buy`.
- **Flyway History:**
  - `V1__init_schema.sql`: Core relational schema and foreign key constraints.
  - `V2__create_refresh_token_table.sql`: Persistent refresh token tracking for sliding sessions and logout revocation.
  - `V3__add_performance_indexes.sql`: Indexes on high-frequency filter and foreign key columns.
  - `V4__seed_gifts.sql` & `V5__seed_dark_themes_and_avatars.sql`: Initial gift catalog (themes, badges, frames, animated avatars).
  - `V6__add_document_file_columns.sql`: Direct-upload metadata (`source_type`, `storage_key`, `file_name`, `mime_type`, `file_size`).

### Main API Groups (Base path: `/api/v1`)
| Module | Base Path(s) | Highlights |
| --- | --- | --- |
| **Auth & Users** | `/auth/*`, `/users/*`, `/admin/users/*` | Local + Google OAuth login, 30-day refresh token rotation, logout revocation, profile & admin management |
| **Classrooms & Joins** | `/classrooms/*`, `/joins/*`, `/admin/classrooms/*`, `/admin/joins/*` | Invite code & QR generation, approval workflow, Excel classroom gradebook export |
| **Documents & Contain** | `/documents/*`, `/contains/*`, `/admin/documents/*` | `LINK` creation, `FILE` multipart upload to B2, authorized `/view` & `/download` streaming, B2 cleanup on delete |
| **Questions, Contests & Tasks** | `/questions/*`, `/contests/*`, `/includes/*`, `/tasks/*` | Polymorphic Quiz/Essay bank, Gemini AI file parsing, contest builder, task scheduling & Excel export |
| **Exam Turns & Grading** | `/contest-turns/*`, `/answers/*` | Start/pause/resume/submit attempts, auto-grade Quiz, manual & AI Essay grading, classroom leaderboard |
| **Shop & Purchases** | `/gifts/*`, `/buys/*`, `/admin/gifts/*`, `/admin/buys/*` | Pessimistic-locked coin deduction, purchase history, equip/unequip cosmetic items |
| **Classroom Meet** | `/meets/{classroomId}/*` | In-memory `ConcurrentHashMap` sessions (max 45), LiveKit JWT tokens, owner heartbeat & auto-cleanup, attendance JSON |

---

## 6. Local Setup & Environment Variables

### Prerequisites
- **Java 21** (JDK 21)
- **Node.js 18+** & npm
- **MySQL 8+** (or TiDB Cloud) with an empty database (e.g., `dbEduQuest`)

### 1. Backend Setup
Copy `.env.example` to `.env` in the repository root and fill in your values (Spring Boot loads `.env` automatically via `spring.config.import: optional:file:.env[.properties]`):

```env
DB_URL=jdbc:mysql://localhost:3306/dbEduQuest
DB_USERNAME=root
DB_PASSWORD=your-db-password
CORS_ALLOWED_ORIGINS=http://localhost:3000
FRONTEND_URL=http://localhost:3000
JWT_SECRET=change-this-to-a-long-random-256-bit-secret
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GEMINI_API_KEY=
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your-livekit-api-key
LIVEKIT_API_SECRET=your-livekit-api-secret
B2_ENDPOINT=https://s3.us-east-005.backblazeb2.com
B2_REGION=us-east-005
B2_KEY_ID=your-b2-key-id
B2_APPLICATION_KEY=your-b2-application-key
B2_BUCKET_NAME=eduquest-docs
```

Run the Spring Boot application (Flyway will automatically apply `V1`–`V6`):

```bash
./gradlew bootRun
```

### 2. Frontend Setup
Copy `frontend/.env.example` to `frontend/.env` and configure:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
VITE_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
```

Install dependencies and start the Vite dev server:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

