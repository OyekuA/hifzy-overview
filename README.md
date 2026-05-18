# Hifzy: Quran Memorisation Revision Companion

> **Team-HifzNG** · Quran Foundation Hackathon · Provision Capital Cycle

**Hifzy** is an offline-first revision tool for Hifz students. It uses spaced repetition and voice recording to help you retain what you've memorised, not just read it once and forget.

---

## Repositories

| | Link |
|---|---|
| 🖥️ **Frontend** (Next.js 16 · WatermelonDB · TypeScript) | [github.com/Muadh-Adekunle-Monsuru/hifzy](https://github.com/Muadh-Adekunle-Monsuru/hifzy) |
| ⚙️ **Backend** (FastAPI · PostgreSQL · Python 3.12) | [github.com/OyekuA/Hifzy-Backend](https://github.com/OyekuA/Hifzy-Backend) |
| 🌐 **Live Demo** | [hifzy-srs.vercel.app](https://hifzy-srs.vercel.app) |

---

## The Problem

Most Quran apps are built around reading streaks and daily page counts. That works for building a habit, but it doesn't solve the harder problem: **forgetting**.

A student can complete a Juz in Ramadan and lose 60% of it by Shawwal because there was no structured system to bring those verses back at the right moment. The traditional solution, a teacher who tracks each student's revision schedule, doesn't scale. Most students revise alone, without a system.

Hifzy is that system.

---

## How It Works

The core loop mirrors the traditional **Rabt** (linking) method of Hifz:

1. The **front** of each flashcard shows a single Ayah (the prompt) and plays its recitation audio automatically.
2. The student **records themselves** reciting the next three Ayahs from memory.
3. The **back** of the card reveals those three Ayahs with official recitation audio for each verse.
4. The student compares their recording to the official audio side by side and grades themselves: **Again / Hard / Good / Easy**.
5. The **SM-2 spaced repetition algorithm** schedules the next review at the exact interval that maximises long-term retention.

Every session is synced to the backend, which forwards the activity to Quran.com via the QF User API, so the student's progress is reflected across the entire Quran.com ecosystem.

---

## Architecture

```mermaid
flowchart TD
    subgraph Client["Client: Next.js + WatermelonDB (LokiJS/IndexedDB)"]
        A[User grades a card] --> B[SM-2 calculates next interval]
        B --> C["Card + ReviewLog written atomically\nto WatermelonDB (single db.write)"]
        C --> D[syncDatabase triggered]
    end

    subgraph Sync["Sync Layer: Two-Phase Push"]
        D --> E["Phase 1: Push Decks → /sync/push\n(surah-mode only; page-mode filtered)"]
        E --> F["Phase 2: Push Cards + ReviewLogs\n→ /sync/push"]
    end

    subgraph Backend["Backend: FastAPI + PostgreSQL"]
        F --> G["sync_service upserts\nDecks · Cards · ReviewLogs\n(ownership-verified, FK-ordered)"]
        G --> H["_write_outbox_entries\nwrites BridgeOutbox rows\n(dedupe_key prevents duplicates)"]
        H --> I["asyncio.create_task\nfires bridge sweep immediately"]
        I --> J{Event type?}
        J -->|reading_session| K["POST /auth/v1/reading-sessions\n(last verse reviewed)"]
        J -->|activity_day| L["POST /auth/v1/activity-days\n(ranges · duration · mushaf · timezone)"]
        J -->|streak_read| M["GET /auth/v1/streaks\n→ cached in User.cached_streak_count"]
    end

    subgraph QF_Content["QF Content API: client_credentials"]
        N["GET /verses/by_range"] --> O["CachedVerse table\n7-day audio staleness window"]
        P["GET /recitations/id/by_chapter/n"] --> O
        Q["GET /verses/random\nGET /verses/by_key"] --> R["DailyVerse table\n1 row per UTC day"]
    end

    subgraph QF_User["QF User API: per-user token"]
        K --> S["Quran.com reading\nsession logged"]
        L --> T["Quran.com activity\nday logged"]
        M --> U["cached_streak_count\nupdated in User table"]
    end

    subgraph Dashboard["Dashboard"]
        U --> V["GET /auth/me\nCurrentStreak shows QF value\n+ 'synced with Quran.com' label"]
        O --> W["Flashcard deck: Arabic text\n+ per-verse audio URLs"]
        R --> X["Daily Verse widget\n+ tafsir_url deep link"]
        W --> Y["StreakHeatmap: 4-bucket intensity\nfrom cards.last_review_date"]
        W --> Z["RetentionStats: live score\nfrom cards.repetitions per range"]
    end
```


---

## Technical Stack

### Frontend

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Local database | WatermelonDB (LokiJS adapter, IndexedDB), offline-first |
| SRS algorithm | SM-2, custom TypeScript implementation (`lib/srs/sm2-algorithm.ts`) |
| Audio | Web Audio API (MediaRecorder), in-browser voice recording |
| UI | Tailwind CSS v4, Radix UI, Framer Motion, Lucide React |
| Mobile | PWA installable via "Add to Home Screen" (Android/iOS), standalone display mode |

### Backend

| Layer | Technology |
|---|---|
| Framework | FastAPI (Python 3.12) |
| Database | PostgreSQL, async via SQLAlchemy 2.0 + asyncpg |
| Migrations | Alembic |
| Auth | OAuth2 Authorization Code + PKCE · HS256 JWT (python-jose) |
| HTTP client | httpx (async) |
| Config | pydantic-settings |

---

## QF API Integration

### Content API: server-to-server (client_credentials)

| Endpoint | Purpose |
|---|---|
| `GET /verses/by_range` | Arabic text (`text_uthmani`) for flashcard decks |
| `GET /recitations/{id}/by_chapter/{n}` | Per-verse audio URLs for the selected reciter |
| `GET /verses/random` | Daily Verse widget, one fetch per UTC day |
| `GET /verses/by_key/{key}` | English translation for the daily verse (translation_id 85) |
| `GET /chapters` | Surah metadata for the range selector UI |
| `GET /resources/recitations` | Available reciters for user preference |

Content tokens are cached server-side with early refresh (5 minutes before expiry) to prevent stampede. Verse data is stored in a `CachedVerse` PostgreSQL table with a 7-day audio staleness window; repeat requests are served from the database, not the QF API.

### User API: OAuth2, user-delegated

| Endpoint | When called |
|---|---|
| `POST /auth/v1/reading-sessions` | After every sync push, last verse reviewed in the session |
| `POST /auth/v1/activity-days` | Per calendar day of activity, with verse ranges, duration, mushaf ID, and timezone |
| `GET /auth/v1/streaks` | After every sync push, result cached in `User.cached_streak_count` |

All User API calls go through a **BridgeOutbox** table. After a sync push, the backend writes outbox rows and fires an `asyncio.create_task` to process them immediately. If the QF API is unavailable, rows retry with exponential backoff (capped at 1 hour). QF API calls are **never blocking**; a QF outage does not affect the user's session.

---

## Key Design Decisions

**Why offline-first?**
Hifz study happens in mosques, on commutes, in areas with unreliable internet. WatermelonDB stores all data locally in IndexedDB. Sync is opportunistic; it runs when a connection is available. The student's session is never blocked by network state.

**Why SM-2?**
SM-2 is the most widely validated spaced repetition algorithm, with 35+ years of research behind it. It is deterministic, interpretable, and requires no training data. FSRS offers better long-term accuracy but requires per-user calibration data that doesn't exist at day zero. SM-2 is the right choice for a new user base. FSRS is on the v2 roadmap.

**Why the Outbox pattern?**
The QF User API is an external dependency. Calling it synchronously inside the sync endpoint would make push latency dependent on QF's response time. The outbox decouples our sync from QF's availability entirely; the push endpoint returns in milliseconds, and QF delivery happens asynchronously with retry.

**Why two-phase sync push?**
PostgreSQL enforces foreign key constraints: a `Card` cannot reference a `Deck` that doesn't exist yet. Pushing decks first, then cards, then review logs respects this ordering without requiring a single large transaction.

**Why atomic card + review log writes?**
Both the card state update and the review log creation happen inside a single `db.write()` call in WatermelonDB. If either fails, neither is committed; the local database never holds a card update without its corresponding review log.

**Why not force recording on every card?**
Pure SRS with mandatory recording leads to fatigue; every card becomes a high-effort task. The current session already includes both listening and recording:

| Mode | Effort | What happens | Status |
|------|--------|-------------|--------|
| Recording | Full | Recite and record, compare to official audio | ✅ Implemented |
| Listening | Passive | Prompt ayah auto-plays on the front card; official reciter audio for all 3 answer verses plays on the back card | ✅ Implemented |
| Reading | Low | Read the ayah silently, tap a grade. No recording needed. | 🔜 v2 |
| Translation | Medium | See the English translation, recall the Arabic verse | 🔜 v2 |

Every card already includes recitation audio playback for both the prompt ayah (front) and the answer verses (back). The student can listen to the official reciter before deciding to record. SM-2 only needs a quality grade (0-5); it does not care how the review happened. This keeps the algorithm intact while giving the student control over session intensity. See the [v2 Roadmap](#whats-next-v2-roadmap) for planned improvements.

---

## Backend API Reference

### Auth `/auth`

| Method | Path | Description |
|---|---|---|
| `GET` | `/auth/login` | Starts OAuth2 PKCE flow, redirects to QF login |
| `GET` | `/auth/callback` | QF redirects here; issues a one-time code to the frontend |
| `POST` | `/auth/exchange` | Frontend exchanges the one-time code for a JWT + refresh token |
| `GET` | `/auth/me` | Returns the logged-in user's profile including `cached_streak_count` |
| `POST` | `/auth/refresh` | Exchanges a refresh token for a new JWT + refresh token pair |
| `POST` | `/auth/logout` | Revokes refresh tokens and clears stored QF tokens |

### Content `/content`

| Method | Path | Description |
|---|---|---|
| `GET` | `/content/verses` | Arabic text + audio URL for a verse or page range |
| `GET` | `/content/metadata` | Surah list and available reciters (cached 1 hour) |
| `GET` | `/content/daily-verse` | Random verse of the day with English translation and `tafsir_url`, cached per UTC day |

### Sync `/sync`

| Method | Path | Description |
|---|---|---|
| `GET` | `/sync/pull` | Returns changes since `lastPulledAt` for decks, cards, review logs, preferences |
| `POST` | `/sync/push` | Accepts local changes, upserts to DB, triggers QF bridge events |

### Goals `/goals`

| Method | Path | Description |
|---|---|---|
| `POST` | `/goals` | Creates a Quran range goal (synced to Quran.com), v2 roadmap |
| `PATCH` | `/goals/{id}` | Updates an existing goal, v2 roadmap |

---

## What's Next (v2 Roadmap)

- **Reading mode**: skip recording entirely, just read and grade. Low-effort revision for tired days.
- **Translation mode**: see the English translation, recall the Arabic verse. Medium-effort revision.
- **Session caps**: limit daily reviews to 20-30 cards, then "You're done for today. Come back tomorrow."
- **Full Surah Recitation**: play any Surah with scrollable Arabic text and verse-by-verse highlighting, using the existing QF Content API recitation integration. Passive listening reinforces memorisation without cognitive load.
- **Goals API integration**: surface `POST /auth/v1/goals` in the settings page so users can set a memorisation target range on Quran.com.
- **Push notifications**: remind users when cards are due, using the Web Push API.
- **Gamification**: streaks, daily goals, and achievement badges to sustain long-term motivation.
- **FSRS algorithm**: optional upgrade from SM-2 once sufficient review history exists to calibrate per-user stability curves.
- **Native mobile app**: optional PWA-to-app store build once demand justifies it. The web app is already installable as a PWA on mobile (Android/iOS) via "Add to Home Screen", with offline-first functionality and standalone display mode.

---

## Team

**Team-HifzNG**: Built with 💛 by **Muadh** and **Abdulquadri** for the Quran Foundation Hackathon (Provision Capital Cycle).

*May Allah accept this work and make it a means of benefit for those who carry His Book in their hearts.*
