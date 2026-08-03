# GreenBridge NGO Hub

A front-end research prototype for **GreenBridge**, a digital operating hub that helps NGO managers organize documents, track projects, discover matching funding opportunities, and turn scattered organizational information into reports — all in one place.

This is a clickable, static prototype built with vanilla HTML/CSS/JS (no build step, no backend). It's designed to demonstrate the product concept for user testing, pitches, and stakeholder feedback.

## Live demo

Once deployed, the app is available as a static site — see [Deployment](#deployment) below.

## Features

- **Dashboard** — KPIs, recent documents, upcoming deadlines, and a task list with a simulated file upload
- **Documents** — searchable document library with categories and a "create document" flow
- **Reports** — status tracking (in progress / pending / completed) and report creation
- **Projects** — a portfolio of active programmes with progress tracking and project creation
- **Funding Opportunities** — ranked grants and funders with match-percentage reasoning and a detail view
- **Application flow** — funding detail → start application → template workspace journey
- **Donors & Partners** — relationship list with contact strength indicators
- **Calendar** — deadlines and meetings laid out on a monthly grid
- **Templates** — reusable document templates by category
- **Settings** — organisation profile management

All data is illustrative and held only in browser memory (`state` object in `app.js`) — refreshing the page resets the session. There is no backend, database, or authentication; the sign-in form is a demo gate with pre-filled credentials.

## Tech stack

- Plain HTML, CSS, and JavaScript — no framework, no build tooling, no dependencies
- Client-side rendering: a single `render()` call re-generates the DOM from an in-memory `state` object on every interaction
- Google Fonts (DM Sans, Manrope) loaded via CDN

## Project structure

```text
.
├── index.html          # App shell / entry point
├── styles.css           # All styling
├── app.js               # App state, view rendering, and event binding
├── README.md            # This file
└── pitch/               # Pitch-deck brief and source worksheets for the GreenBridge concept
    └── README.md
```

## Getting started

No installation or build step is required — this is a static site.

```bash
# clone the repo
git clone <repo-url>
cd <repo-folder>

# serve it locally (any static file server works), e.g.:
python3 -m http.server 4173
# or
npx serve -l 4173
```

Then open `http://127.0.0.1:4173` in your browser. Demo sign-in fields are pre-filled — press **Sign in** to enter the app.

## Deployment

This project is a static site with no server-side requirements, so it deploys as-is to any static host. It is configured for [Vercel](https://vercel.com):

```bash
npm i -g vercel   # if not already installed
vercel            # preview deployment
vercel --prod     # production deployment
```

## Pitch deck

The [`pitch/`](./pitch) folder contains the working brief, narrative structure, and source worksheets for a Kawasaki-style pitch deck introducing the GreenBridge concept — see `pitch/README.md` for the full brief.

## Status

This is an early-stage, front-end-only research prototype intended for concept validation and user testing, not a production application.
