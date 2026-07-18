# activelog

> The essential, domain-agnostic, location-and-time-annotated voice transcriber.
> A phone opens it, presses start, talks. Every minute a timestamp and location are injected. Done talking? Get a markdown file.
> That's it. No opinions about what you're doing on the water or anywhere else.

## What It Is

A standalone PWA. No dependencies on any fishing system, vessel network, or domain knowledge.

**Features:**
- 🎙️ Web Speech API transcription (Chrome/Safari, offline-capable)
- 📍 Geolocation injected every 60 seconds (configurable)
- 📝 Markdown session files (local storage + download)
- 🔍 Local full-text search across sessions
- ☁️ Optional Cloudflare D1 sync (bring your own account or use the host's)
- 💾 Works fully offline — sync when online

**What it is NOT:**
- Not a fishing app
- Not a vessel management system
- Not tied to any industry

## Architecture

```
activelog/
├── src/
│   └── index.html          # The entire PWA (one file, no deps)
├── worker/
│   └── src/
│       └── index.ts        # Optional Cloudflare Worker (D1 sync)
├── schema.sql               # D1 schema (generic, no domain fields)
├── wrangler.toml
├── package.json
└── README.md
```

## D1 Schema (generic)

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  title TEXT,
  started_at TEXT NOT NULL,
  ended_at TEXT,
  annotation_count INTEGER DEFAULT 0,
  word_count INTEGER DEFAULT 0,
  tags TEXT DEFAULT '[]',
  raw_markdown TEXT NOT NULL,
  synced_at TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE annotations (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  timestamp TEXT NOT NULL,
  latitude REAL,
  longitude REAL,
  speed REAL,
  heading REAL,
  text_before TEXT,
  text_after TEXT,
  tags TEXT DEFAULT '[]',
  important INTEGER DEFAULT 0,
  FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE
);
```

No `depth`, no `water_temp`, no `vocabulary`, no `species`. Those are domain extensions that belong in downstream forks.

## Extension Points

ActiveLog exposes a clean extension contract:

```javascript
// Hooks that downstream apps can override:

// 1. Data source — override to use vessel NMEA, drone telemetry, etc.
ActivelogDataSource.getPosition() → { lat, lon, speed?, heading? }

// 2. Annotation format — override to add domain fields
ActivelogConfig.formatAnnotation(pos, timestamp) → string

// 3. Voice commands — extend with domain-specific commands
ActivelogConfig.voiceCommands = [
  { pattern: /mark catch/, action: () => {...} }
]

// 4. Session enrichers — post-process sessions before save
ActivelogConfig.enrichSession(session) → session

// 5. UI panels — add domain-specific UI
ActivelogConfig.customPanels = [vocabOverlay, depthGauge, ...]
```

## Embed / Fork

**Option A: Embed** — include `activelog.js` in your app, mount it in a div, configure via the hooks above.

**Option B: Fork** — copy `src/index.html`, modify for your domain. The core is ~500 lines of vanilla JS.

**Option C: Use as-is** — just open the page and talk. Get markdown files. Done.

## License

MIT
