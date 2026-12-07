# RePlay

RePlay is a game-discovery and gaming-journal web app. It combines a player's stated preferences with game metadata from RAWG to rank suggestions, and uses Supabase for accounts and saved data.

## What it currently does

- **Discover games:** browse trending, upcoming, genre-based, and tag-based game lists using RAWG metadata.
- **Build a Gaming DNA profile:** save preferred genres, franchises, selected favorite game IDs, weekly playtime, budget, graphics preference, playstyles, difficulty, and mechanics.
- **Get recommendations:** describe a mood or type of game in plain language. RePlay maps a small set of supported phrases to RAWG genre/tag queries, combines the returned candidates, and ranks them with a deterministic weighted scoring function.
- **See why a game ranked:** recommendation cards show matching genres, mechanics/tags, rating, playtime fit, and franchise matches where available.
- **Give recommendation feedback:** likes and dislikes are saved in Supabase. Saved likes add a small repeat-match bonus and saved dislikes receive a ranking penalty when that same game appears again.
- **Save a wishlist:** add games to a personal wishlist.
- **Track sessions and view analytics:** log play sessions and view summaries based on the session data entered in the app.

> **Recommendation note:** The current recommendation engine is rule-based, not a trained machine-learning model or an LLM. Mood input is matched against a fixed list of keywords. RAWG supplies game metadata; RePlay calculates the ranking locally in the browser.

## Tech stack

- React 18 and TypeScript
- Vite
- Tailwind CSS
- React Router
- Zustand for application state
- Supabase Auth and Postgres for user data
- RAWG Video Games Database API for game metadata
- Recharts for analytics visualizations
- Framer Motion for interface animation
- Lucide React for icons

## Requirements

- Node.js 18 or newer
- npm
- A RAWG API key
- A Supabase project

## Run locally

1. Clone this repository:

   ```bash
   git clone https://github.com/isheehehehehe/Replay.git
   cd Replay
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local environment file:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell, use `Copy-Item .env.example .env` instead.

4. Fill in the values in `.env`:

   ```env
   VITE_RAWG_API_KEY=your_rawg_api_key
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

5. Create the database tables and row-level security policies by running [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL Editor.

6. Start the development server:

   ```bash
   npm run dev
   ```

   Vite prints the local development URL (normally `http://localhost:5173`).

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run the TypeScript project build and create a production bundle |
| `npm run preview` | Preview the production bundle locally |
| `npm run lint` | Run ESLint |

## Project layout

```text
Replay/
├── src/
│   ├── components/
│   │   ├── discover/       # Reusable game discovery components
│   │   ├── layout/         # Shared application layout and navigation
│   │   └── ui/             # Small interface components
│   ├── lib/
│   │   ├── data.ts         # Supabase data operations and analytics calculations
│   │   ├── dna.ts          # Gaming profile classification and recommendation scoring
│   │   ├── rawg.ts         # RAWG API requests
│   │   ├── store.ts        # Zustand application/authentication state
│   │   ├── supabase.ts     # Supabase client
│   │   └── types.ts        # Shared TypeScript types
│   ├── pages/              # Route-level screens
│   ├── App.tsx             # Routes and application shell
│   ├── index.css           # Global styles
│   └── main.tsx            # React entry point
├── supabase/
│   └── schema.sql          # Tables and row-level security policies
├── .env.example            # Environment variable template
├── package.json
└── README.md
```

## Environment and security

- `.env` is local configuration and must not be committed.
- The `VITE_` prefix means values are included in the browser bundle. Only use the Supabase anon/publishable key in the frontend; never put a Supabase service-role key or other server secret in a `VITE_` variable.
- Apply the supplied row-level security policies before using account-specific data.
- RAWG requests are made from the browser in this version, so the RAWG key is also visible to users of the deployed client. For a production deployment where the key must remain private, proxy RAWG requests through a server-side function.

## Current limitations

- Mood parsing is keyword-based and supports only the phrases/rules defined in `src/lib/dna.ts`; it does not understand arbitrary natural language.
- The recommendation weights are hand-set constants. They are not learned from user behaviour.
- Favorite game IDs are stored as part of the Gaming DNA profile and are omitted from the recommendation candidate list to avoid suggesting a selected favorite again. Their metadata is not currently used to infer additional genre preferences.
- Feedback currently affects ranking only when the same game appears in a later candidate set; it does not train a model or infer preferences across similar games.
- Session analytics reflect the information manually entered by the user; the app does not automatically sync playtime or achievements from Steam, Xbox, PlayStation, or other platforms.

## Database

The SQL in `supabase/schema.sql` defines the profile, Gaming DNA, play-session, wishlist, recommendation-feedback, and goals tables. Row-level security policies restrict each user's rows to that authenticated user. Review the schema before applying it to an existing Supabase project.

## Further work

Potential extensions include platform account imports, richer preference inference from game metadata, tests for the ranking rules, server-side API proxying, and more detailed analytics. These are ideas for future development and are not represented as completed features.

## Maintainer

Isheeta Dhabria
