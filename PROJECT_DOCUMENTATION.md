# NEUROPUZZLE 2.0 — PROJECT DOCUMENTATION

---

## CONTENTS

| S.NO | PARTICULARS        | PAGE NO. |
|------|--------------------|----------|
| 1    | Abstract           | 1        |
| 2    | Introduction       | 2        |
| 3    | Basic Information  | 3        |
| 4    | Advantages         | 11       |
| 5    | Flow Chart         | 14       |
| 6    | Source Code        | 15       |
| 7    | Output Screens     | 29       |
| 8    | Conclusion         | 32       |

*(Page numbers are indicative; adjust when you paste into Word/PDF.)*

---

## 1. Abstract

NeuroPuzzle 2.0 is a web-based cognitive training application that presents multiple puzzle types—pattern recognition, mathematics, Sudoku-style logic, aptitude, word analogy, and memory—in a single cohesive experience. The system is designed to engage users through adaptive difficulty, scoring, session analytics, achievements, and a competitive leaderboard.

The application uses a **static frontend** built with HTML, CSS, and JavaScript. User accounts and sessions are stored in the **browser (localStorage)** for simplicity during development and local use. For **hosted deployment**, a **MySQL** database is integrated through a lightweight **Node.js (Express)** API that stores aggregated **leaderboard statistics** (high score, games played, average accuracy, best game type) so rankings persist across devices and browsers.

Key outcomes include: reduced reliance on per-browser-only leaderboards for production, clearer separation between **client gameplay** and **server-side persistence**, and an interface suitable for educational or recreational brain-training scenarios. The project demonstrates how modern web technologies can combine client-side interactivity with a relational database for scalable score tracking.

---

## 2. Introduction

Traditional puzzle or “brain training” experiences are often fragmented across apps or paper worksheets, with little continuity in progress tracking or fair comparison between players. NeuroPuzzle 2.0 addresses this by offering **one platform** with several puzzle modes, **unified scoring**, **progression (XP, levels, streaks)**, and **personal analytics**.

In a **local-only** setup, all user and game data lives in the browser. While convenient, this does not suit shared hosting where users expect a **global leaderboard**. The extended architecture adds **MySQL** (for example via **XAMPP** on a developer machine) and a small **REST API** so that when a player completes a game, the server can **update or insert** their leaderboard row and the **Leaderboard** page can **fetch top players** from the database.

The system supports **regular play** and optional **daily challenge** flows, visual feedback (timer, combo, hints), and post-game **result screens** with grades and rank. An **admin** role exists for demonstration purposes (default credentials documented in code comments).

This introduction highlights the motivation: combine engaging puzzles with **persistent, queryable** leaderboard data for real-world hosting.

---

## 3. Basic Information

NeuroPuzzle 2.0 provides a structured digital environment for short cognitive training sessions. It replaces ad-hoc puzzle practice with **tracked sessions**, **accuracy metrics**, and **long-term progression** stored per user in the browser, while the **leaderboard** can be backed by MySQL for production.

### 3.1 Roles

- **User (player)** — Registers or logs in, selects puzzle types, plays games, views stats and leaderboard.
- **Admin** — Pre-seeded account for administrative/demo access (see `js/auth.js` comments).

### 3.2 Key Features

- Multi-type puzzles: pattern, math, logic (Sudoku), aptitude, word (analogy), memory.
- Adaptive difficulty engine adjusting challenge based on recent performance.
- Scoring with time bonus and combo multiplier.
- XP, levels, streaks, and achievements (`progression.js`).
- Per-user analytics: sessions, accuracy breakdown by type, charts (`dashboard.html`).
- Leaderboard with filters by game type; rank display (`leaderboard.html`, `result.html`).
- Optional **MySQL leaderboard API** (`server/`) for hosted deployments.

---

### 3.3 System Analysis

#### Existing System (typical manual / fragmented approach)

- Practice scattered across books or unrelated apps.
- No unified history or fair cross-user ranking.
- Browser-only storage does not sync across machines.

#### Proposed System (NeuroPuzzle 2.0)

- Single web app with consistent UI and navigation.
- Session and stats tracking in the client.
- Server + MySQL for **shared leaderboard** when API is running and configured.

#### Feasibility Study

- **Technical feasibility:** HTML/CSS/JS frontend; Node + Express + `mysql2`; MySQL/MariaDB (e.g. XAMPP).
- **Operational feasibility:** Standard browser; optional local static server; API runs with `npm start`.
- **Economic feasibility:** Open stack; hosting cost depends only on server + DB provider.

---

### 3.4 System Design

**Architecture (with database):**

- **Client (browser):** HTML pages + JavaScript modules handle UI, game logic, local auth, and local analytics.
- **Application server:** Express receives JSON requests (submit score, list leaderboard, user rank).
- **Database:** MySQL stores `player_stats` (username, high_score, games, avg_accuracy, best_type, last_game).

**Architecture (without API):**

- Leaderboard and analytics fall back to **localStorage** where implemented.

---

### 3.5 Modules

1. **Authentication Module** (`js/auth.js`)  
   Registration, login, session in localStorage; default admin bootstrap.

2. **Puzzle Engine** (`js/puzzles.js`, `js/aptitude-bank.js`)  
   Question generation, daily challenge, type-specific rendering hooks used by `game.html`.

3. **Game Controller** (`game.html` inline script)  
   Timer, HUD, submission, adaptive updates, session end, redirect to results.

4. **Analytics Module** (`js/analytics.js`)  
   Sessions, rounds, scores, stats; optional API calls for leaderboard submit/fetch/rank.

5. **Progression Module** (`js/progression.js`)  
   XP, levels, streaks, achievements, lifetime score (localStorage).

6. **Adaptive Difficulty** (`js/adaptive.js`)  
   Evaluates rounds and windows to adjust difficulty.

7. **Leaderboard API** (`server/index.js`)  
   REST endpoints connecting to MySQL.

8. **Presentation Pages**  
   `login.html`, `select.html`, `game.html`, `result.html`, `leaderboard.html`, `dashboard.html`, `learn.html`, `admin.html`.

---

### 3.6 Implementation

| Layer        | Technology |
|-------------|------------|
| Frontend    | HTML5, CSS3, JavaScript (ES modules pattern via IIFEs) |
| Local data  | `localStorage`, `sessionStorage` (e.g. result payload) |
| Backend API | Node.js, Express, `mysql2`, `dotenv`, `cors` |
| Database    | MySQL (schema in `server/schema.sql`) |
| Tools       | VS Code / Cursor, XAMPP (MySQL), Node.js |

**Features implemented (summary):**

- User registration and login (client-side).
- Multiple puzzle types with shared game flow.
- Scoring, accuracy, max difficulty tracking per session.
- Dashboard charts (Chart.js) and achievement grid.
- Leaderboard UI with type filters.
- MySQL-backed leaderboard when API is configured (`DATABASE_SETUP.md`).

---

### 3.7 System Requirements

#### Hardware (recommended)

- Processor: Intel i3 or equivalent or above  
- RAM: 4 GB minimum (8 GB recommended)  
- Storage: Sufficient for Node + MySQL + project files  
- Display: 1280×720 or higher recommended  
- Input: Keyboard and mouse  
- Network: Required if using remote API or hosted DB  

#### Software

- Operating System: Windows 10/11 (or macOS/Linux for development)
- Browser: Chrome, Edge, or Firefox (recent versions)
- **XAMPP** (optional): MySQL/MariaDB + phpMyAdmin for local DB
- **Node.js**: LTS version for running `server/`
- Editor: VS Code or Cursor

---

### 3.8 Workflow

#### User (player) workflow

1. Open app (via local server or hosted site).  
2. **Register** or **login** on `login.html`.  
3. **Select** puzzle type or daily challenge on `select.html`.  
4. **Play** on `game.html` (timer, hints, submit answers).  
5. View **result** on `result.html` (score, grade, rank).  
6. Check **leaderboard** (`leaderboard.html`) and **personal stats** (`dashboard.html`).  
7. **Logout** from navigation when needed.

#### Administrator workflow (demo)

1. Login with admin credentials (see `js/auth.js`).  
2. Use `admin.html` for admin-oriented views as implemented in the project.

#### Data flow (leaderboard with MySQL)

1. Game completes → `Analytics.endSession` updates local stats.  
2. Client **POST** `/api/leaderboard/submit` with username, score, accuracy, game type.  
3. Server upserts row in `player_stats`.  
4. Leaderboard page **GET** `/api/leaderboard` to render top players.

---

## 4. Advantages

1. **Multiple puzzle types** in one application.  
2. **Adaptive difficulty** keeps challenge appropriate to performance.  
3. **Clear feedback:** timer, combo, hints, post-round explanations where applicable.  
4. **Progression system:** XP, levels, streaks, achievements increase engagement.  
5. **Analytics dashboard** visualizes trends and per-type accuracy.  
6. **Leaderboard** motivates competition; **MySQL** enables shared rankings when hosted.  
7. **Separation of concerns:** game logic in JS modules; persistence API isolated in `server/`.  
8. **Deployable path:** static files can be served by any web server; API + DB on backend host.

### Future Enhancements

- Server-side authentication (JWT/sessions) and password hashing on the server.  
- Store full session history in the database, not only leaderboard aggregates.  
- Real-time leaderboard updates (WebSockets).  
- Mobile app or PWA offline mode.  
- Anti-cheat: validate scores server-side with puzzle seeds or replays.  
- Admin API for moderation and analytics export.

### Limitations

- **Client-side auth** is not suitable for high-security production without a real backend.  
- **localStorage** is browser- and device-specific; clearing storage loses local progress.  
- Leaderboard integrity depends on API availability and optional future server validation.  
- Default admin credentials in code are for **demo only**—must be changed for any public deployment.  
- Node.js must be installed and running for MySQL leaderboard features (unless rewritten in PHP, etc.).

---

## 5. Flow Chart

High-level system flow (textual flow chart):

```
                    ┌─────────────┐
                    │   START     │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ Open App    │
                    │ (browser)   │
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │ Registered / Logged in? │
              └──────┬──────────┬──────┘
                  No │          │ Yes
         ┌──────────▼──┐   ┌────▼─────────┐
         │ Login/       │   │ Select game  │
         │ Register     │   │ (select.html)│
         └──────┬───────┘   └────┬─────────┘
                │                │
                └────────┬───────┘
                         │
                  ┌──────▼──────┐
                  │ Play game   │
                  │ (game.html) │
                  └──────┬──────┘
                         │
                  ┌──────▼──────┐
                  │ End session │
                  │ Save stats  │
                  └──────┬──────┘
                         │
              ┌──────────▼──────────┐
              │ API configured &    │
              │ running?            │
              └──┬──────────────┬───┘
            Yes  │              │ No
     ┌───────────▼───┐   ┌──────▼──────────┐
     │ POST score to │   │ Update local      │
     │ MySQL via API │   │ leaderboard only  │
     └───────┬───────┘   └──────┬────────────┘
             │                  │
             └────────┬─────────┘
                      │
               ┌──────▼──────┐
               │ result.html │
               │ (score/rank)│
               └──────┬──────┘
                      │
         ┌────────────┼────────────┐
         │            │            │
  ┌──────▼──────┐ ┌───▼────┐ ┌─────▼─────┐
  │ Leaderboard │ │Dashboard│ │ Play again│
  └─────────────┘ └────────┘ └───────────┘
```

Mermaid version (for tools that support it):

```mermaid
flowchart TD
  A[Start] --> B[Open application]
  B --> C{Logged in?}
  C -->|No| D[Login or Register]
  C -->|Yes| E[Select game type]
  D --> E
  E --> F[Play game.html]
  F --> G[End session / compute score]
  G --> H{API + MySQL available?}
  H -->|Yes| I[POST /api/leaderboard/submit]
  H -->|No| J[Local leaderboard only]
  I --> K[result.html]
  J --> K
  K --> L[Leaderboard / Dashboard / Play again]
```

---

## 6. Source Code

The project is organized as static pages, shared styles, JavaScript modules, and an optional server folder.

### 6.1 Main HTML pages

| File            | Purpose |
|-----------------|--------|
| `login.html`    | User login and registration entry. |
| `select.html`   | Game type selection, daily challenge entry, navigation. |
| `game.html`     | Active gameplay, timer, HUD, puzzle rendering. |
| `result.html`   | Final score, grade, accuracy, leaderboard rank. |
| `leaderboard.html` | Top players table and filters. |
| `dashboard.html`   | Charts and personal statistics. |
| `learn.html`    | Learning/help content. |
| `admin.html`    | Admin-oriented UI (as implemented). |

### 6.2 JavaScript modules (`js/`)

| File             | Purpose |
|------------------|--------|
| `auth.js`        | localStorage users, session, login/logout/register. |
| `analytics.js`   | Sessions, scoring helpers, stats, leaderboard (local + API). |
| `progression.js` | XP, levels, achievements, streaks. |
| `adaptive.js`    | Difficulty adjustment logic. |
| `puzzles.js`     | Puzzle generation and engine integration. |
| `aptitude-bank.js` | Aptitude question bank. |

### 6.3 Styles

| File           | Purpose |
|----------------|--------|
| `css/styles.css` | Global layout, components, theme. |

### 6.4 Backend and database (`server/`)

| File              | Purpose |
|-------------------|--------|
| `index.js`        | Express app, routes: health, submit, list, rank. |
| `package.json`    | Dependencies and `npm start` script. |
| `schema.sql`      | MySQL database and `player_stats` table. |
| `.env.example`    | Sample environment variables for DB connection. |

### 6.5 Documentation

| File                 | Purpose |
|----------------------|--------|
| `DATABASE_SETUP.md`  | Steps to connect MySQL and run the API. |
| `PROJECT_DOCUMENTATION.md` | This report. |

*(For a printed report, you may append abbreviated code listings from `server/index.js` and key functions in `analytics.js`; full listing is omitted here for length.)*

---

## 7. Output Screens

Describe expected UI output (for screenshots in your PDF):

1. **Login / Register** — Form fields, validation messages, branding.  
2. **Select game** — Welcome banner, XP strip, puzzle type cards, daily challenge.  
3. **Game screen** — Level progress, score, accuracy, difficulty bar, timer ring, puzzle card, hint panel.  
4. **Result screen** — Large final score animation, letter grade, rank badge, performance bars, achievement section if unlocked.  
5. **Leaderboard** — Top three podium layout, filter buttons, table rows with rank, score, accuracy, games.  
6. **Dashboard** — High score, accuracy, games, rank; Chart.js graphs; session table; achievements grid.  
7. **Learn** — Educational content layout.  
8. **Admin** — Admin-specific panels as built in `admin.html`.  
9. **phpMyAdmin (optional)** — `neuropuzzle.player_stats` rows after playing with API enabled.

---

## 8. Conclusion

NeuroPuzzle 2.0 delivers an interactive brain-training web application with multiple puzzle modes, adaptive difficulty, and rich client-side progression. The addition of a **MySQL-backed leaderboard API** addresses a key limitation of browser-only storage when the project is **hosted**: scores and rankings can be **shared and queried** reliably.

While client-side authentication and storage remain suitable for prototypes and local demos, production systems should move identity and sensitive data to a secure server. Overall, the project demonstrates a practical path from a **static educational game** to a **database-connected** deployment suitable for coursework portfolios and further enhancement.

---

*Document generated for NeuroPuzzle 2.0 (frontend + optional `server/` leaderboard API).*
