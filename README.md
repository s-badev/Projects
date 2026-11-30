# 📖 BookBuddy — Bulgarian Reading Diary & Personal Library

<p>
  <a href="https://bookbuddy-bg.netlify.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Open%20Web%20App-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://bookbuddy-bg.netlify.app/index.html?demo=1">
    <img src="https://img.shields.io/badge/Demo%20Library-Try%20with%20Sample%20Data-6D28D9?style=for-the-badge" alt="Demo Library" />
  </a>
</p>

[![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Grid%20%C2%B7%20Container%20Queries%20%C2%B7%203D-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![SVG Charts](https://img.shields.io/badge/SVG-Hand--built%20Charts-FFB13B?logo=svg&logoColor=black)](#-journal--statistics-observatory)
[![Google Books](https://img.shields.io/badge/Google%20Books-Cover%20Search-4285F4?logo=google&logoColor=white)](#-cover-search)
[![Open Library](https://img.shields.io/badge/Open%20Library-Covers%20by%20ISBN-2C5282)](#-cover-search)
[![PWA](https://img.shields.io/badge/Service%20Worker-Offline%20Cache-5A0FC8?logo=pwa&logoColor=white)](#-offline-and-demo-mode)
[![Tests](https://img.shields.io/badge/Node%20Test%20Runner-30%20passing-339933?logo=node.js&logoColor=white)](#-tests)
[![Netlify](https://img.shields.io/badge/Netlify-Deployed-00C7B7?logo=netlify&logoColor=white)](https://www.netlify.com/)
[![Status](https://img.shields.io/badge/Status-Release%20Candidate-brightgreen)](#-project-status)

**BookBuddy** is a Bulgarian reading diary and personal library that runs entirely in the browser. You keep your own bookshelf, log reading sessions, follow a weekly goal and a reading streak, explore your year in hand-built SVG charts and close the year with an editorial annual issue.

It is built with **plain HTML, CSS and vanilla JavaScript**: no framework, no bundler, no `npm install`, no account and no backend. Data lives in `localStorage`, a **service worker** keeps the app available offline, **Google Books** and **Open Library** provide real covers, and the statistics module is covered by **Node.js unit tests**.

The visual direction is called **„Читалня нощем“** (“Reading room at night”): an editorial serif layout, a 3D book, a wooden bookshelf and a dark observatory for the statistics. The user-facing UI is Bulgarian; the code and this documentation are English-friendly for technical review.

---

## 🌐 Live Demo

| Page                     | URL                                                        |
| ------------------------ | ---------------------------------------------------------- |
| Web app                  | https://bookbuddy-bg.netlify.app/                          |
| Demo library (sample data) | https://bookbuddy-bg.netlify.app/index.html?demo=1       |
| Add a book               | https://bookbuddy-bg.netlify.app/form.html                 |

`?demo=1` loads a full sample library in `sessionStorage`, so reviewers can click everything without touching a real personal library.

---

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%"><img src="readme-ai-project/docs/shots/integ-home-1440-light.png" alt="Home: currently reading, 3D book, weekly goal" /><br /><sub><b>Home</b> — currently reading, 3D book, weekly goal, streak</sub></td>
    <td width="50%"><img src="readme-ai-project/docs/shots/integ-journal-1440-light.png" alt="Journal and statistics observatory" /><br /><sub><b>Journal</b> — year map, streak ring, monthly rhythm</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="readme-ai-project/docs/shots/integ-details-1440-dark.png" alt="Book details dialog in dark theme" /><br /><sub><b>Book details</b> — progress, notes and sessions (dark theme)</sub></td>
    <td width="50%"><img src="readme-ai-project/docs/shots/integ-issue-1440-light.png" alt="Annual issue" /><br /><sub><b>Annual issue „Брой 2026“</b> — the year in numbers</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="readme-ai-project/docs/shots/covers-form-1440-dark.png" alt="Add book form with cover search" /><br /><sub><b>Add a book</b> — search by title or author, real covers</sub></td>
    <td width="50%"><img src="readme-ai-project/docs/shots/integ-home-390-dark.png" alt="Mobile home in dark theme" width="220" /><br /><sub><b>Mobile</b> — 390 px, dark theme</sub></td>
  </tr>
</table>

<p align="center">
  <img src="readme-ai-project/docs/shots/shelf-1440-dark-demo.jpg" alt="Approved shelf prototype and the implemented wooden bookshelf" /><br />
  <sub><b>My Library</b> — approved prototype (left) and the implemented wooden bookshelf (right)</sub>
</p>

---

## ✨ Highlights

* 📚 **Wooden bookshelf** with three shelves — Reading, Finished, To read — where title and author decide the spine style, color, height and tilt, and page count decides the thickness.
* 📖 **3D book on the home page** with a typographic cover and a bookmark ribbon that grows with the percentage read.
* ✍️ **Reading sessions** by date and pages, with notes, edit and delete.
* 🎯 **Weekly goal, daily pulse and streak** with a configurable minimum of pages per day.
* 🏆 **Challenges** („Седмичен спринт“, „Серия 14 дни“) and a **Top 5** of most-read books.
* 🌌 **Statistics observatory**: year map, streak ring, monthly rhythm, session pulse and most-read authors, all hand-built SVG.
* 🗞️ **Annual issue**: pages read, finished books, longest streak, top author, strongest month and an index of finished books.
* 🔎 **Real covers** from Google Books and Open Library, with a typographic fallback cover.
* 🌓 **Light, dark and system theme**, AA contrast and `prefers-reduced-motion` support everywhere.
* ⌨️ **Keyboard-first shelf**: one Tab stop, arrows, Home and End, Enter to open a book.
* 📴 **Offline support** through a service worker.
* 🧪 **Demo mode** with sample data isolated in `sessionStorage`.
* ✅ **30 automated tests** for statistics, covers, shelf layout, sessions, markup safety and the service worker.

---

## 🧭 Application Flow

```mermaid
flowchart TD
  A[Visitor opens BookBuddy] --> B{Demo mode?}
  B -- "?demo=1" --> C[Sample library in sessionStorage]
  B -- No --> D[Personal library in localStorage]
  C --> E[Home]
  D --> E
  E --> F[Currently reading + 3D book]
  E --> G[Weekly goal, streak, challenges, Top 5]
  E --> H[My Library shelf]
  H --> I[Book details dialog]
  I --> J[Log a reading session]
  J --> K[Progress, streak and stats update]
  K --> L[Journal and statistics observatory]
  K --> M[Annual issue]
  H --> N[Add or edit a book]
  N --> O[Cover search: Google Books, Open Library]
  O --> P[Validated save]
  P --> H
```

---

## 📋 Project Description

**BookBuddy** answers two simple questions: *what am I reading* and *how much have I read*.

You add books by title, author or ISBN, pick a real cover, then log every reading session with the pages you read and an optional note. BookBuddy turns those sessions into progress, a streak, weekly and daily goals, challenges and a full year of statistics.

The project started as a simple reading tracker and was redesigned step by step into a reading room: an editorial home page, a realistic bookshelf, a statistics observatory and an annual issue. Every redesign step was built on a feature branch, checked at 390, 1024 and 1440 px in both themes, and merged into `main`.

### „Читалня нощем“ visual design

The design follows an approved visual mockup (`docs/mock/bookbuddy_mockup_v4.html`) and a separate approved shelf prototype (`docs/mock/bookbuddy_shelf_prototype.html`). Both are treated as exact targets, not inspiration. The home page uses large kinetic serif titles, the library is a dark wooden bookcase, and the statistics live on a night-sky “calendar constellation”.

---

## 🖥️ Implemented Screens

* Home (`#home`)
* My Library shelf (`#books`)
* Book details dialog
* Journal and statistics observatory (`#journal`)
* Annual issue (`#issue`)
* Add book (`form.html`)
* Edit book (`form.html?id=<bookId>`)
* Log / edit reading session dialog
* Settings (weekly goal, streak minimum, theme)
* Empty states for home and journal

---

## 🚀 Key Features

### 🏠 Home

* Editorial header with current month and colophon.
* Kinetic serif title of the book you are reading (`setKineticText` in `src/motion.js`), fully accessible to screen readers.
* 3D volume with a typographic cover (14 geometric CSS ornaments), a bookmark ribbon driven by `--read`, and a soft tilt on pointer move.
* Large typographic weekly goal, current streak in days, challenges and a Top 5 by pages actually read.

### 📚 My Library

* Wooden bookcase with three shelves: „Чета сега“, „Прочетени“, „За четене“.
* Spine style, color, height and tilt come from title and author; thickness (22–64 px) comes from the page count.
* Wide screens wrap books to new rows; under 700 px each shelf scrolls horizontally.
* The most recently read book faces cover-out; with 10+ finished books the three oldest form a stack.
* Search by title or author, filter by status, sort.
* Two-sided book preview with cover, notes and sessions.

### 🌌 Journal & Statistics Observatory

* **I · Year map** — SVG map of every day of the year (52–53 weeks × 7 days) with 5 intensity levels, separated by size, shape and contrast, plus a hidden table by month for screen readers.
* **II · Streak ring** — two concentric SVG rings: weekly goal outside, daily pulse inside, current streak in the center.
* **III · Monthly rhythm and session pulse** — 12-month pages profile plus pulses for the last 24 sessions, with strongest month, average pages per session and per active day.
* **Literary profile** — top 6 authors by pages read.
* **IV · Reading notes** — editorial chronicle of sessions with edit and delete, and an illustrated empty state.

### 🗞️ Annual Issue

* Year selector.
* Pages from sessions (formatted for `bg-BG`, e.g. `4 493`), finished books, longest streak, most-read author, strongest month.
* Chronological index of confirmed finished books.

### 🔎 Cover Search

* „Търси книга по заглавие или автор“ suggests editions from **Google Books** and **Open Library**.
* A selection fills title, author, ISBN and page count when the provider has them.
* Covers load lazily, without HTTP referrer, in a reserved 2:3 box; a local typographic cover is shown while loading or on error.
* Only HTTPS cover URLs from allowed hosts are saved.
* 300 ms debounce, shared in-flight requests, 6 s timeout, one retry on 429/5xx, and a `localStorage` cache of up to 200 results for 30 days.

### 📝 Book Form

* Add and edit books with validation for title, author, total pages, current page, ISBN-10 / ISBN-13 and a 300-character note with a live counter.
* Bulgarian validation messages.

---

## 📴 Offline and Demo Mode

| Mode            | Behavior                                                                          |
| --------------- | --------------------------------------------------------------------------------- |
| Personal        | Books, sessions, goals, challenges and theme are stored in `localStorage`         |
| Demo (`?demo=1`) | A sample library is loaded into `sessionStorage`; the personal library is untouched |
| Offline         | `sw.js` caches the app files (`bookbuddy-static-*`) and serves them without network |

---

## 🗃️ Data Model

```mermaid
erDiagram
  BOOK ||--o{ READING_LOG : has
  SETTINGS ||--o{ READING_LOG : "goal and streak rules"
  CHALLENGE ||--o{ READING_LOG : "measured by"

  BOOK {
    string id
    string title
    string author
    string isbn
    number totalPages
    number currentPage
    string coverUrl
    string notes
    object completion
  }

  READING_LOG {
    string id
    string bookId
    date dateISO
    number pages
    number appliedPages
    string note
  }

  SETTINGS {
    number weeklyGoalPages
    number minPagesForStreakDay
  }

  CHALLENGE {
    string id
    string type
    string title
    number target
    boolean active
  }
```

| Storage key                   | Content                                   | Repository            |
| ----------------------------- | ----------------------------------------- | --------------------- |
| `bookbuddy_books`             | Books                                     | `BookRepo`            |
| `bookbuddy_reading_logs`      | Reading sessions                          | `LogRepo`             |
| `bookbuddy_settings`          | Weekly goal and streak minimum            | `SettingsRepo`        |
| `bookbuddy_challenges`        | Challenge state                           | `ChallengeRepo`       |
| `bookbuddy_theme`             | `light`, `dark` or `system`               | `theme.js`            |
| `bookbuddy_cover_cache`       | Cover search cache                        | `CoverService`        |
| `bookbuddy_demo_initialized`  | Demo data flag (`sessionStorage`)         | `appStorage.js`       |

The redesign keeps the existing `bookbuddy_*` keys, so updating the app needs no data migration.

---

## 🏗️ Architecture

```text
BookBuddy/
|-- CLAUDE.md                       # Development and design rules for AI agents
|-- README.md
`-- readme-ai-project/              # Web app root (served as static files)
    |-- index.html                  # Home, Library, Journal, Issue and dialogs
    |-- form.html                   # Add / edit book
    |-- favicon.svg
    |-- sw.js                       # Service worker, offline cache
    |-- styles/
    |   `-- style.css               # Tokens, themes, 3D book, shelf, charts
    |-- src/
    |   |-- main.js                 # Home, journal, dialogs, demo data
    |   |-- form.js                 # Book form controller
    |   |-- shelf.js                # Interactive shelf and keyboard navigation
    |   |-- shelfLayout.js          # Spine size, color, tilt and row layout
    |   |-- stats.js                # Pure statistics functions (UMD + ES module)
    |   |-- issue.js                # Annual issue
    |   |-- motion.js               # Kinetic titles, count-up numbers, "Прочетено" stamp
    |   |-- coverSearch.js          # Cover search UI in the form
    |   |-- services/
    |   |   |-- bookRepo.js
    |   |   |-- logRepo.js
    |   |   |-- settingsRepo.js
    |   |   |-- challengeRepo.js
    |   |   `-- coverService.js     # Google Books + Open Library
    |   `-- utils/
    |       |-- appStorage.js       # localStorage / sessionStorage switch, SW registration
    |       |-- theme.js            # Light / dark / system theme
    |       `-- validate.js         # Form and ISBN validation
    |-- tests/                      # Node.js unit tests
    `-- docs/
        |-- AI_CONTEXT.md           # Technical context and data flows
        |-- UI_STYLE.md             # Design system, color and motion tokens
        |-- UI_REFERENCE.md         # Screens, DOM structure, components
        |-- COVERS.md               # Cover search service
        |-- RELEASE_NOTES_DRAFT.md  # Release candidate notes and checks
        |-- mock/                   # Approved visual mockups
        `-- shots/                  # Screenshots by stage
```

Scripts are loaded with classic `<script>` tags in a fixed order; repositories expose small global APIs, and `stats.js` works both in the browser and in Node.js tests.

---

## 🧰 Technology Stack

| Layer           | Technology                                                                 |
| --------------- | -------------------------------------------------------------------------- |
| Markup          | HTML5, native `<dialog>`, Popover API                                      |
| Styles          | CSS3: custom properties, Grid, container queries, 3D transforms            |
| Logic           | Vanilla JavaScript (ES6+), no framework, no build step                     |
| Charts          | Hand-built SVG                                                             |
| Typography      | Source Serif 4 and Inter (Google Fonts, Cyrillic) with system fallbacks    |
| Data            | `localStorage`, `sessionStorage` for demo mode                             |
| Covers          | Google Books API, Open Library Covers API                                  |
| Offline         | Service Worker                                                             |
| Tests           | Node.js built-in test runner (`node --test`)                               |
| Hosting         | Netlify                                                                    |
| Development     | AI-assisted (OpenAI Codex, Claude Code) with design mockups as exact targets |

---

## ♿ Accessibility and Motion

* Every component works in light and dark theme with AA contrast.
* All animations respect `prefers-reduced-motion: reduce`.
* Kinetic titles keep the full text available to screen readers.
* The year map has a hidden data table for screen readers.
* Visible hover, focus and pressed states on every interactive element.
* Shelf books are a single Tab stop with arrow-key navigation.
* Icons are inline SVG, not emoji.

---

## 💻 Local Development Setup

No `npm install` and no build are needed. Serve `readme-ai-project/` with any static server (the service worker needs `http://`, not `file://`):

```bash
# Option 1
npx serve readme-ai-project -l 8094

# Option 2
python -m http.server 8094 --directory readme-ai-project
```

Open:

```text
http://127.0.0.1:8094/index.html            # personal library
http://127.0.0.1:8094/index.html?demo=1     # demo library with sample data
http://127.0.0.1:8094/form.html             # add a book
```

---

## 🧪 Tests

```bash
node --test readme-ai-project/tests/*.test.mjs
```

| Test file                    | Covers                                              |
| ---------------------------- | --------------------------------------------------- |
| `stats.test.mjs`             | Aggregations, streaks, monthly and yearly stats     |
| `coverService.test.mjs`      | Cover search, URL rules, cache, retries             |
| `shelfLayout.test.mjs`       | Spine size, tilt, rows and stacks                   |
| `sessionEffect.test.mjs`     | How sessions change book progress                   |
| `markupBoundary.test.mjs`    | User text stays text (no HTML injection)            |
| `serviceWorker.test.mjs`     | Offline cache install and update                    |

Expected result: **30 passing, 0 failing**.

---

## 🌍 Deployment

| Setting           | Value                                   |
| ----------------- | --------------------------------------- |
| Platform          | Netlify                                 |
| Live URL          | https://bookbuddy-bg.netlify.app/       |
| Build command     | none                                    |
| Publish directory | `readme-ai-project`                     |
| Backend           | none                                    |
| Secrets           | none required                           |

An optional Google Books API key can be set through `window.BOOKBUDDY_CONFIG.googleBooksKey`. Browser keys are public, so restrict it to the Google Books API and the site’s referrers. No key is stored in the repository.

---

## 🧪 Quick Test Guide

1. Open the demo library:

   ```text
   https://bookbuddy-bg.netlify.app/index.html?demo=1
   ```

2. On **Home**, check the current book, the 3D volume, the weekly goal, the streak, challenges and Top 5.
3. Open **Библиотека**, move through the shelf with the arrow keys and press Enter on a book.
4. Log a reading session and watch progress, streak and statistics update.
5. Open **Дневник** and check the year map, the streak ring, the monthly rhythm and the reading notes.
6. Open **Брой 2026** and check the yearly figures and the index of finished books.
7. Click **Добави книга**, search for a title and pick a cover.
8. Switch between light and dark theme in **Настройки**.

---

## ✅ Testing Checklist

* Home loads with current book, goal, streak, challenges and Top 5.
* Shelf groups books by status and supports keyboard navigation.
* Book details open with cover, notes and sessions.
* Sessions can be added, edited and deleted.
* Finishing a book shows the „Прочетено“ stamp.
* Journal charts render in both themes.
* Annual issue shows correct totals for the selected year.
* Cover search returns results and saves the chosen cover.
* Form validation blocks invalid ISBN, pages and long notes.
* Demo mode does not change the personal library.
* App opens offline after the first visit.
* No horizontal overflow at 390, 1024 and 1440 px.
* All 30 unit tests pass.

---

## ✅ Project Status

| Item                                   | Status            |
| -------------------------------------- | ----------------- |
| Book catalog (add, edit, delete)       | Done              |
| Reading sessions and notes             | Done              |
| Weekly goal, daily pulse and streak    | Done              |
| Challenges and Top 5                   | Done              |
| Home redesign „Читалня нощем“          | Done              |
| Wooden bookshelf by approved prototype | Done              |
| Journal and statistics observatory     | Done              |
| Annual issue                           | Done              |
| Cover search (Google Books, Open Library) | Done           |
| Light / dark / system theme            | Done              |
| Demo mode                              | Done              |
| Offline service worker                 | Done              |
| Unit tests (30)                        | Done              |
| Release candidate on Netlify           | In progress       |

### Planned

* User accounts and cloud sync (today all data stays in the browser).
* More reading formats: e-book (%), online (%), audio (time).
* Reading timer for live sessions.
* JSON / CSV export and import.
* Content Security Policy and extra security headers on Netlify.

---

## 🧾 Project Information

| Field       | Value                                                   |
| ----------- | ------------------------------------------------------- |
| Project     | BookBuddy                                               |
| Type        | Bulgarian reading diary and personal library (client-side web app) |
| Author      | Stefan Badev                                            |
| Email       | [stefan.badev@yahoo.com](mailto:stefan.badev@yahoo.com) |
| GitHub Repo | https://github.com/s-badev/BookBuddy                    |
| Live URL    | https://bookbuddy-bg.netlify.app/                       |
| Deployment  | Netlify                                                 |

---

## ⚠️ Notes

* All data stays in the user’s browser. Clearing site data deletes the library, so there is no shared server data to protect or leak.
* Google Books can return HTTP 429 without an API key; Open Library is used as the fallback.
* Coverage of Bulgarian titles and editions varies between providers; ISBN and author help choose the right edition.
* The app folder is named `readme-ai-project` for historical reasons; it is the web root.
* Screenshots in `docs/shots` document each redesign stage, including before/after comparisons.

---

## 🎯 Conclusion

BookBuddy is a framework-free reading diary that feels like a reading room: a real bookshelf, a 3D book, a statistics observatory drawn in SVG, an annual issue, real covers, offline support and tested statistics, all in plain HTML, CSS and JavaScript.

The project demonstrates client-side data modeling, accessible UI, motion design with reduced-motion support, API integration with caching and fallbacks, offline support, automated tests and AI-assisted development guided by approved design mockups.

Built by **Stefan Badev** as a personal project and portfolio piece in AI-assisted web development.
