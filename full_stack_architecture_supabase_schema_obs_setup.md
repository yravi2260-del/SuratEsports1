# Surat Esports Arena — Full-Stack Architecture, Database Schema & OBS Setup

**Brand:** SURAT ESPORTS ARENA (Surat, Gujarat, India)  
**Organizers:** Ravikumar (Main Organizer) & Chandu (Co-Organizer)  
**Timezone:** `Asia/Kolkata` (IST) — Default Night Slots: 8–9 PM, 9–10 PM, 10–11 PM, 11 PM–12 AM  

---

## 1. Modular React + TypeScript Architecture

```text
src/
├── adapters/
│   ├── backendAdapter.ts       # Interface for DB/Auth (Supabase, Firebase, or Demo Mode)
│   └── supabaseAdapter.ts      # Free-tier Supabase implementation (env-configured)
├── types/
│   └── domain.ts               # Users, Organizers, Tournaments, Registrations, Matches, Sponsors
├── utils/
│   ├── grouping.ts             # Balanced 48 -> 4x12 auto-grouping & Fisher-Yates shuffle
│   ├── scoring.ts              # Configurable Battle Royale placement + elim point engine
│   └── csvExport.ts            # Google Sheets-compatible CSV & printable PDF triggers
├── pages/
│   ├── public/                 # Home, TournamentListing, TournamentDetails, PlayerRegistration
│   ├── admin/                  # 15-section Command Center (Ravikumar & Chandu RBAC)
│   └── overlays/               # 6 transparent 16:9 OBS Browser Source routes
└── components/                 # Reusable dark-gaming UI primitives from DESIGN.md
```

---

## 2. Supabase / PostgreSQL Schema (13 Core Entities)

```sql
-- Organizers & Role-Based Access Control
CREATE TABLE organizers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id),
  name TEXT NOT NULL,
  role TEXT CHECK (role IN ('main_organizer', 'co_organizer')) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Tournaments (Supports Free Fire, BGMI, Valorant, TBD dates, Night slots)
CREATE TABLE tournaments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  game TEXT NOT NULL DEFAULT 'Free Fire',
  game_mode TEXT NOT NULL,
  format TEXT CHECK (format IN ('Solo', 'Duo', 'Squad', 'Clash Squad')) NOT NULL,
  status TEXT CHECK (status IN (
    'Draft','Upcoming','Registration Open','Registration Closed',
    'Check-in Open','Live','Completed','Cancelled'
  )) NOT NULL DEFAULT 'Draft',
  tournament_date DATE, -- Nullable for TBD
  night_slot TEXT DEFAULT '9:00 PM – 10:00 PM IST',
  timezone TEXT NOT NULL DEFAULT 'Asia/Kolkata',
  max_teams INT NOT NULL,
  entry_fee_inr INT DEFAULT 0,
  prize_pool_inr INT DEFAULT 0,
  scoring_config JSONB NOT NULL DEFAULT '{"elim_points": 1, "placement": [12,9,8,7,6,5,4,3,2,1,0,0]}',
  rules TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Registrations with Duplicate Prevention (UID + Phone per Tournament)
CREATE TABLE registrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  registration_code TEXT UNIQUE NOT NULL,
  tournament_id UUID REFERENCES tournaments(id) ON DELETE CASCADE,
  team_name TEXT,
  captain_name TEXT NOT NULL,
  captain_ign TEXT NOT NULL,
  captain_uid TEXT NOT NULL,
  whatsapp_number TEXT NOT NULL,
  city TEXT DEFAULT 'Surat',
  payment_utr TEXT, -- 12-digit UPI UTR / Transaction ID for Direct UPI verification
  payment_status TEXT CHECK (payment_status IN ('Free','Pending Verification','Verified','Failed')) DEFAULT 'Free',
  status TEXT CHECK (status IN ('Pending','Approved','Rejected','Waitlisted')) DEFAULT 'Pending',
  roster JSONB NOT NULL DEFAULT '[]',
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE (tournament_id, captain_uid),
  UNIQUE (tournament_id, whatsapp_number)
);

-- Groups, Matches & Private Room Credentials
CREATE TABLE groups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tournament_id UUID REFERENCES tournaments(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  round_name TEXT DEFAULT 'Qualifiers'
);

CREATE TABLE matches (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  group_id UUID REFERENCES groups(id) ON DELETE CASCADE,
  match_number INT NOT NULL,
  map_name TEXT NOT NULL,
  scheduled_at TIMESTAMPTZ,
  room_id TEXT,       -- Protected by RLS: visible only to organizers & approved players
  room_password TEXT, -- Protected by RLS: visible only to organizers & approved players
  status TEXT DEFAULT 'Scheduled'
);

CREATE TABLE match_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
  registration_id UUID REFERENCES registrations(id) ON DELETE CASCADE,
  placement INT NOT NULL,
  eliminations INT NOT NULL DEFAULT 0,
  placement_points INT NOT NULL DEFAULT 0,
  total_points INT NOT NULL DEFAULT 0
);

-- Sponsors (Private financial amount hidden from public views)
CREATE TABLE sponsors (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  logo_url TEXT,
  website TEXT,
  contact_person TEXT,
  package TEXT CHECK (package IN ('Title Sponsor','Gold Sponsor','Silver Sponsor','Supporting Partner')),
  sponsorship_amount_inr INT, -- Admin-only column
  placement TEXT DEFAULT 'l-shape',
  display_duration_sec INT DEFAULT 5,
  priority INT DEFAULT 1,
  is_active BOOLEAN DEFAULT true
);

CREATE TABLE announcements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tournament_id UUID REFERENCES tournaments(id) ON DELETE SET NULL,
  category TEXT NOT NULL,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE settings (
  key TEXT PRIMARY KEY,
  value JSONB NOT NULL
);
```

---

## 3. Security & RLS Policies

- **No hardcoded secrets:** Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env.local` (never commit `.env` files). When absent, the app runs in explicit **Demo Mode** and never fakes database persistence.
- **Private Room Credentials:** `matches.room_id` and `matches.room_password` are restricted via PostgreSQL Row-Level Security to authenticated `organizers` and `registrations` with `status = 'Approved'`.
- **Private Sponsor Financials:** Public queries select from a `public_sponsors` view that omits `sponsorship_amount_inr`.

---

## 4. Sample OBS Studio Scene Setup (1920x1080)

1. **Game Capture** — Mobile screen mirror / emulator capture (Base Layer)
2. **Webcam** — Caster / Organizer camera (Corner PIP)
3. **Microphone** — Caster Audio Input
4. **Browser Source: Scoreboard** — `https://<domain>/overlay/scoreboard` (`1920x1080`, Transparent)
5. **Browser Source: Sponsors** — `https://<domain>/overlay/sponsors?layout=l-shape&obs=1` (`1920x1080`, Transparent)
6. **Browser Source: Match Info** — `https://<domain>/overlay/match-info` (`1920x1080`, Transparent)

---

## 5. Google Sheets & CSV Export Structure

Exports generate UTF-8 `.csv` files directly importable into Google Sheets (`File -> Import -> Upload`) without Google Apps Script:
- `registrations.csv`: `Registration_ID, Tournament, Format, Team_Name, Captain_IGN, FreeFire_UID, WhatsApp, City, Status`
- `groups.csv`: `Group_Name, Slot_Number, Registration_ID, Team_Name, Captain_IGN`
- `leaderboard.csv`: `Rank, Team_Name, Matches_Played, Placement_Points, Eliminations, Total_Points, Qualified`
