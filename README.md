# NCF Soccer Analytics

**A match data portal for the New College of Florida men's soccer team.**

Built as an independent study project. Events tagged from match video are imported into a Postgres database, and the portal turns them into match and player analysis the coaching staff can open after every game.

## What it does

- **Match analysis.** Shot maps, pass maps, passing networks, touch maps and a match summary for every game.
- **Goalkeeper analysis.** Shots faced and goals conceded, mapped on the goal.
- **Player hub.** A profile for each player with match by match stats and a radar.
- **Data import.** Upload a CSV of tagged events (template in `public/templates/events_template.csv`). Rows are validated and linked to the match and players.
- **Roster and fixtures.** The staff manages the roster, and fixtures sync from the team calendar.
- **Access by role.** Google sign in through Supabase Auth, with admin, importer and viewer roles.

## Stack

Next.js 16 and React 19, Supabase (Postgres, Auth, Edge Functions), Recharts and custom SVG pitch visualizations. Deployed on Vercel.

## Data model

`players`, `matches`, `match_lineups` and `events`, plus `profiles` for user roles. Migrations live in `supabase/migrations/`.

## Run locally

1. Copy `.env.local.example` to `.env.local` and fill in the Supabase values.
2. `npm install`
3. `npm run dev` and open `http://localhost:3000`.

Environment variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NCF_CALENDAR_ICS_URL`, `SITE_URL`.

The live app holds team data, so access requires a staff account.

## Author

Felipe Chiesa · [LinkedIn](https://www.linkedin.com/in/felipe-chiesa) · Data Science at New College of Florida
