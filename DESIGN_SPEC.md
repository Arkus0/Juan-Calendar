# Juan Calendar - MVP Design Specification

## 1. User Flow: Event Creation & Ripple Effect

This flow describes how a user creates an event and how the "Ripple Effect" (contextual suggestions) interacts with the user, including conflict resolution.

**Actors:** User, App (Frontend), Logic Engine (Ripple).

1.  **Input:**
    *   User opens app (Web or Android).
    *   User types natural language input into the "Quick Add" bar.
        *   *Example:* "Reunión de estrategia con Cliente X el martes a las 10am"
2.  **Processing (NLP - Local Regex/Keyword):**
    *   App parses the string locally.
    *   **Extracted Data:**
        *   Title: "Reunión de estrategia con Cliente X"
        *   Date: Next Tuesday
        *   Time: 10:00 AM
        *   Duration: 1h (Default)
    *   **Category Detection:**
        *   Keyword "Reunión" detected. -> **Category: MEETING**
3.  **Ripple Effect Calculation:**
    *   System detects Category `MEETING` triggers Ripple.
    *   **Draft Suggestions:**
        *   *Prep:* 09:45 AM - 10:00 AM (15 min)
        *   *Follow-up:* 11:00 AM - 11:15 AM (15 min)
4.  **Conflict Check & Presentation:**
    *   **Scenario A: No Conflicts**
        *   App displays "Event Preview".
        *   Shows Main Event (Blue).
        *   Shows Ghost/Dotted Blocks for Prep & Follow-up.
        *   **Action:** User clicks "Confirm All" or toggles off specific suggestions.
    *   **Scenario B: Conflict Detected (e.g., "Gym" event exists 09:00 - 09:55)**
        *   Prep block (09:45-10:00) overlaps with "Gym".
        *   **UI Alert:** "⚠️ Conflicto: Tu 'Preparación' choca con 'Gym'."
        *   **Options Presented:**
            1.  *Auto-Adjust:* "Mover 'Preparación' a 09:55-10:00 (5 min)" (Shorten).
            2.  *Shift Previous:* "Mover 'Gym' para terminar 09:45" (if possible/user allowed).
            3.  *Manual:* "Elegir otra hora" (Opens picker).
            4.  *Ignore:* "No programar preparación".
5.  **Finalization:**
    *   User confirms selection.
    *   App saves:
        *   1 Main Event (`Reunión`)
        *   (Optional) 1 Prep Event (`Preparación: Reunión...`) linked to Parent.
        *   (Optional) 1 Follow-up Event (`Acta: Reunión...`) linked to Parent.
    *   Sync Trigger: Events are pushed to Supabase and synced to External Calendars (Google/Outlook) if connected.

---

## 2. Database Schema (Supabase / PostgreSQL)

Designed to support the Parent-Child relationships and External Sync.

```sql
-- ENUMS
CREATE TYPE event_type AS ENUM ('event', 'prep', 'followup', 'task');
CREATE TYPE event_status AS ENUM ('confirmed', 'tentative', 'cancelled');
CREATE TYPE sync_provider AS ENUM ('google', 'outlook', 'apple');

-- USERS
CREATE TABLE profiles (
  id UUID REFERENCES auth.users NOT NULL PRIMARY KEY,
  email TEXT,
  full_name TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

-- INTEGRATIONS (For Sync)
CREATE TABLE user_integrations (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  provider sync_provider NOT NULL,
  access_token TEXT NOT NULL, -- Encrypted in real app
  refresh_token TEXT,         -- Encrypted in real app
  expires_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  UNIQUE(user_id, provider)
);

-- EVENTS
CREATE TABLE events (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,

  -- Core Data
  title TEXT NOT NULL,
  description TEXT,
  start_time TIMESTAMP WITH TIME ZONE NOT NULL,
  end_time TIMESTAMP WITH TIME ZONE NOT NULL,

  -- Logic & Classification
  category TEXT DEFAULT 'general', -- e.g., 'meeting', 'focus', 'travel'
  event_type event_type DEFAULT 'event', -- 'prep', 'followup' are subtypes

  -- Ripple / Relationship
  parent_event_id UUID REFERENCES events(id) ON DELETE CASCADE, -- NULL if main event

  -- Sync Data
  external_id TEXT, -- ID from Google/Outlook
  sync_source sync_provider, -- 'google' if imported, NULL if local origin
  last_synced_at TIMESTAMP WITH TIME ZONE,

  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- INDEXES
CREATE INDEX idx_events_user_time ON events(user_id, start_time, end_time);
CREATE INDEX idx_events_parent ON events(parent_event_id);
```

---

## 3. Pseudocode: `generateContextualSuggestions`

Handles the logic for creating suggestions and detecting conflicts.

```javascript
/**
 * Generates ripple suggestions (Prep/Follow-up) for a main event.
 * @param {Object} mainEvent - The parsed event object {title, start, end, category}
 * @param {Array} existingEvents - List of events surrounding the target time
 * @returns {Object} { suggestions: [], conflicts: [] }
 */
function generateContextualSuggestions(mainEvent, existingEvents) {
    const suggestions = [];
    const conflicts = [];

    // 1. CONFIGURATION (Could be user preferences later)
    const RIPPLE_RULES = {
        'MEETING': { prep: 15, followUp: 15 }, // minutes
        'PRESENTATION': { prep: 30, followUp: 15 },
        'WORKSHOP': { prep: 15, followUp: 30 }
    };

    // Detect Category (Simple Keyword Match if not provided)
    let category = mainEvent.category;
    if (!category) {
        const titleLower = mainEvent.title.toLowerCase();
        if (titleLower.includes('reunión') || titleLower.includes('meeting')) category = 'MEETING';
        else if (titleLower.includes('presentación') || titleLower.includes('demo')) category = 'PRESENTATION';
    }

    const rules = RIPPLE_RULES[category];

    // If no rules for this category, return empty
    if (!rules) return { suggestions, conflicts };

    // 2. CALCULATE PREP BLOCK
    if (rules.prep > 0) {
        const prepEnd = mainEvent.start; // Prep ends when meeting starts
        const prepStart = subtractMinutes(prepEnd, rules.prep);

        const prepBlock = {
            type: 'prep',
            title: `Preparación: ${mainEvent.title}`,
            start: prepStart,
            end: prepEnd,
            duration: rules.prep
        };

        // Check Conflict
        const conflict = findOverlap(prepBlock, existingEvents);
        if (conflict) {
            conflicts.push({
                type: 'prep_conflict',
                proposedBlock: prepBlock,
                conflictingEvent: conflict,
                message: `Prep overlaps with ${conflict.title}`,
                // Suggestions for resolution
                resolutions: [
                    {
                        label: 'Shorten Prep',
                        action: 'resize',
                        newStart: conflict.end, // Start after the conflict ends
                        newEnd: prepEnd
                    },
                    {
                        label: 'Move Previous Event',
                        action: 'reschedule_prev',
                        targetId: conflict.id
                    }
                ]
            });
        } else {
            suggestions.push(prepBlock);
        }
    }

    // 3. CALCULATE FOLLOW-UP BLOCK
    if (rules.followUp > 0) {
        const followStart = mainEvent.end;
        const followEnd = addMinutes(followStart, rules.followUp);

        const followBlock = {
            type: 'followup',
            title: `Acta/Seguimiento: ${mainEvent.title}`,
            start: followStart,
            end: followEnd,
            duration: rules.followUp
        };

        // Check Conflict
        const conflict = findOverlap(followBlock, existingEvents);
        if (conflict) {
             conflicts.push({
                type: 'followup_conflict',
                proposedBlock: followBlock,
                conflictingEvent: conflict,
                message: `Follow-up overlaps with ${conflict.title}`
            });
        } else {
            suggestions.push(followBlock);
        }
    }

    return { suggestions, conflicts };
}

// Helper: Check if block A overlaps with any event in list B
function findOverlap(block, eventsList) {
    return eventsList.find(e =>
        (block.start < e.end && block.end > e.start)
    );
}
```

---

## 4. Folder Structure (React Native + Expo + Supabase)

Proposed structure for "Juan Calendar".

```
juan-calendar/
├── assets/                 # Images, fonts
├── src/
│   ├── app/                # Expo Router (File-based routing)
│   │   ├── (tabs)/         # Main App Tabs
│   │   │   ├── index.tsx   # Daily View (Home)
│   │   │   ├── three-day.tsx # 3-Day View
│   │   │   └── settings.tsx
│   │   ├── _layout.tsx     # Root Layout
│   │   └── [modal].tsx     # Event Creation / Edit Modal
│   │
│   ├── components/         # Reusable UI Components
│   │   ├── EventCard.tsx   # Displays event (Solid for main, dotted for sub)
│   │   ├── TimeGrid.tsx    # The calendar grid visualization
│   │   └── InputBar.tsx    # NLP Input field
│   │
│   ├── core/               # Core Logic & Algorithms (Modular)
│   │   ├── nlp/
│   │   │   └── parser.ts   # Regex/Keyword parser
│   │   ├── ripple/
│   │   │   └── generator.ts # The 'generateContextualSuggestions' logic
│   │   └── date-utils.ts
│   │
│   ├── services/           # External Data Services
│   │   ├── supabase.ts     # Supabase Client init
│   │   ├── auth.ts         # Auth logic
│   │   ├── events.ts       # CRUD for events
│   │   └── sync/           # Logic for External Calendar Sync
│   │       ├── google.ts
│   │       └── outlook.ts
│   │
│   ├── types/              # TypeScript Interfaces
│   │   └── index.ts        # Event, User, Suggestion types
│   │
│   └── constants/          # Colors, Configs
│       └── theme.ts
│
├── .env                    # Supabase Keys
├── app.json                # Expo Config
├── babel.config.js
├── package.json
└── tsconfig.json
```
