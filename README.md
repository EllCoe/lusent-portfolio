# Lusent

Lusent is a mobile-first travel planning app for Belize trips.

The goal is simple: help a traveler understand what matters right now, without asking them to decode raw weather data, route details, operator notes, or trip logistics on their own.

**Live demo:** https://demo.lusent.bz  
**Demo credentials:** available on request

## The Quick Tour

If I had 90 seconds to show Lusent, this is the path:

1. Sign in with the demo traveler account.
2. Open the seeded Placencia trip.
3. Review the trip planner and day context.
4. Check the **Near Placencia now** tile for a short local read.
5. Expand **Now** to see live weather advisories and forecast updates.
6. Tap **Today's picks & tips** on the tile for area guidance in that timeframe.
7. Open Daypack to see the offline-ready trip support flow.

That tour shows the core idea: Lusent is not trying to be a giant travel dashboard. It is trying to be the useful thing in your pocket when the day starts moving.

## Screenshots

### Login

![Login screen](screenshots/lus-login.png)

### Seeded Placencia trip

![Placencia trip planner](screenshots/lus-Placencia%20trip.png)

### Near-now weather tile

Short local read on the trip view — what matters near Placencia right now, with a path into picks and tips.

![Near Placencia now weather tile](screenshots/lus-near-now.png)

### Now bar weather advisories

Expanded **Now** bar with live advisories and forecast headlines — sargassum risk, marine warnings, and current conditions.

![Now bar weather advisories](screenshots/lus-weather.png)

### Daypack

![Daypack offline trip support](screenshots/lus-daypack.png)

## What I Built

I built Lusent as a full-stack product, not just a frontend prototype.

Some of the main pieces:

- A React and TypeScript traveler app
- Python backend services
- Supabase-backed authentication
- PostgreSQL and Redis infrastructure
- Docker Compose deployments
- nginx edge routing
- CI checks for frontend and backend behavior
- A separate recruiter demo environment at `demo.lusent.bz`

The demo environment is isolated from production. It has its own compose stack, database and cache volumes, Supabase project, seeded recruiter login, and sample Belize trip.

## Product Highlights

### Near-now weather guidance

Weather is easy to overbuild. Most people do not need a wall of raw forecast text while they are trying to decide whether to move a boat trip or find a covered lunch spot.

The near-now tile stays short. **Today's picks & tips** opens a sheet with what to do around that area in that timeframe. Expand **Now** when you want the live advisory and forecast layer.

### Planner and trip context

The app keeps the trip front and center: destination, dates, stops, planned days, and the small signals that change what someone should do next.

### Offline daypack

Daypack is the offline support layer. It is designed for the moments when a traveler may not have a clean connection but still needs key trip details and safety information.

### Demo

The demo is not production wearing a different label. It is an isolated environment with its own services and data, so I can show the product without exposing real users or admin surfaces.

## Tech Stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Python services
- **Auth:** Supabase
- **Data:** PostgreSQL, Redis
- **Infra:** Docker Compose, nginx
- **CI:** GitHub Actions
- **Deployment:** VPS-hosted prod and demo stacks

## Engineering Notes

Here are a few examples of the kind of work behind the demo.

### Isolated demo stack

I built `demo.lusent.bz` as its own environment instead of pointing at production. The demo has separate containers, volumes, auth configuration, routing, and seeded data.

That means the demo can be reset, tested, and shared without touching production users.

### Same-origin demo API

The demo originally used a separate API subdomain, which made auth cookies more fragile. I moved the demo frontend to call the API through `demo.lusent.bz/api`, keeping the browser flow cleaner and easier to reason about.

### CRLF auth bug

One of the more interesting bugs was a demo login failure that looked like a normal `401`. The root cause was Windows CRLF line endings in the VPS `.env.demo` file, which corrupted env values passed into the gateway.

The fix was not just "change the password." I traced the auth path, found the environment issue, normalized line endings in the deploy wrapper, reset the seeded password flow, and verified login through the browser.

### Weather copy polish

The first weather tile was technically correct but too noisy. It surfaced forecast-style language where the user needed a short read.

I changed the model so the tile stays brief and complete, area guidance lives in the picks/tips sheet, and live conditions stay in the Now bar advisories.

## The Short Version

If you're reviewing this quickly:

- **Problem:** I needed a safe way to show Lusent to recruiters without exposing production data or admin tools.
- **What I built:** I created an isolated demo environment with its own Docker Compose stack, auth project, database, cache, routing, seeded user, and seeded trip.
- **Hardest bug:** Demo login failed because Windows CRLF line endings corrupted env vars on the VPS. I traced it through the auth flow, fixed deploy-time normalization, and made the seeded login reliable.

## What To Look For In The Demo

When you open the demo, the best flow is:


login -> seeded Placencia trip -> near-now tile -> Now advisories -> picks/tips sheet -> daypack


That path shows the product at the level I care about most: not just code that runs, but a user flow that makes sense.

