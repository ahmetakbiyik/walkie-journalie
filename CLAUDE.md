# Walkie-Journalie

A location-based journaling app. As users walk, they capture journal entries — text, photos, and voice — pinned to real-world locations. At the end of a walk, they have a living map of their day.

## Core Concept
- Movement triggers journaling prompts
- Entries are pinned to GPS coordinates
- Journal = a map of moments, not a list of text
- Visual (camera/photos) + audio (voice memos, ambient) + text entries
- Revisit past walks and see memories at the same locations

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Mobile | React Native (Expo SDK 51+) |
| Backend | FastAPI (Python 3.11+) |
| Database | Supabase (PostgreSQL + PostGIS) |
| Real-time | Supabase Realtime |
| Maps | Mapbox (react-native-maps with Mapbox) |
| Camera | Expo Camera + Expo Image Picker |
| Audio | Expo AV (recording + playback) |
| Location | Expo Location (background location tracking) |
| Storage | Supabase Storage (photos, audio files) |
| Auth | Supabase Auth |
| Build | Expo EAS |
| Backend hosting | Hetzner VPS |

---

## Project Structure

```
walkie-journalie/
├── mobile/                  # Expo React Native app
│   ├── app/                 # Expo Router (file-based routing)
│   │   ├── (tabs)/
│   │   │   ├── walk.tsx     # Active walk screen with map
│   │   │   ├── journal.tsx  # Past walks/entries list
│   │   │   └── profile.tsx  # User profile
│   │   ├── entry/
│   │   │   └── [id].tsx     # Single entry detail
│   │   └── _layout.tsx
│   ├── components/          # Reusable UI components
│   ├── hooks/               # Custom hooks (useLocation, useAudio, etc.)
│   ├── lib/                 # Supabase client, helpers
│   ├── stores/              # Zustand state management
│   └── assets/
├── backend/                 # FastAPI
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/         # API routes
│   │   ├── models/          # Pydantic models
│   │   ├── services/        # Business logic
│   │   └── db/              # Supabase/PostGIS queries
│   ├── requirements.txt
│   └── Dockerfile
├── supabase/
│   └── migrations/          # SQL migrations
└── CLAUDE.md
```

---

## Key Features (build in this order)

1. **Walk session** — start/stop a walk, track GPS route in background
2. **Entry capture** — add text, photo, or voice note pinned to current location
3. **Walk map** — view the route with entry pins on a map
4. **Journal list** — browse past walks by date
5. **Memory replay** — revisit a past walk, entries appear as you approach their location
6. **Audio ambience** — ambient sound recording during walks (optional)

---

## Database Schema (PostGIS)

```sql
-- walks: a single walking session
walks (id, user_id, started_at, ended_at, route GEOGRAPHY(LINESTRING))

-- entries: a journal moment pinned to a location
entries (id, walk_id, user_id, type, text, photo_url, audio_url, location GEOGRAPHY(POINT), created_at)
```

---

## Agent Instructions

Agents work from GitHub Issues. When picking up an issue:

1. **Read this CLAUDE.md first** — understand the project before writing code
2. **One issue = one PR** — don't bundle unrelated changes
3. **Mobile-first** — all features must work on iOS and Android
4. **Offline-aware** — assume users have poor signal while walking; cache aggressively
5. **Test on both platforms** — note any platform-specific behavior in PR description
6. **Keep PRs small** — prefer multiple focused PRs over one large one
7. **Never hardcode secrets** — use environment variables via `.env` and `app.config.js`

### Issue labels agents should pick up:
- `agent-ready` — issue is fully specced and ready to implement
- `bug` — fix and add a regression note in PR

### Commit style:
```
feat: add voice recording to entry capture
fix: location tracking stops in background on iOS
chore: update Supabase client to v2
```

---

## Environment Variables

### Mobile (`mobile/.env`)
```
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
EXPO_PUBLIC_MAPBOX_TOKEN=
EXPO_PUBLIC_API_URL=
```

### Backend (`backend/.env`)
```
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
DATABASE_URL=
```

---

## Non-obvious Decisions

- **Background location**: Use Expo Location's background task — requires special app permissions. iOS is stricter than Android.
- **Audio recording**: Always request microphone permission before starting a walk.
- **Map pins**: Cluster pins when zoomed out (too many pins = unreadable map).
- **Route storage**: Store as PostGIS LINESTRING for efficient geo queries. Simplify the route on save (don't store every GPS point).
- **Offline**: Queue entries locally (AsyncStorage/SQLite) when offline, sync on reconnect.
