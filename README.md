# Syrma SGS Equipment Management System — Static Build

This is a **plain HTML/CSS/JS** version of your app — no build step, no Node server, no npm install required to run it. Just three files, ready to push straight to GitHub Pages.

## Files

```
your-repo/
├── index.html     ← the app shell (header, forms, tables, modals)
├── app.js         ← all application logic (auth, CRUD, QR, export)
└── style.css      ← custom theme styles (glass panels, LED glows, etc.)
```

## What changed from the version you uploaded

Your original files came from Google AI Studio, which expected a **Vite build step** (compiling Tailwind CSS, bundling `app.js`, etc.) and included unused scaffolding for a Gemini API key, an Express server, and a `package.json` full of build tools — none of which your app actually uses at runtime. The app itself is 100% plain JavaScript with zero framework dependencies.

To make it run directly in a browser with no build step, two things were changed:

1. **`index.html`** — replaced the Vite-compiled `<link rel="stylesheet" href="/style.css">` (which required Tailwind to be compiled first) with the **Tailwind CDN script** (`<script src="https://cdn.tailwindcss.com"></script>`), and changed `/style.css` and `/app.js` to relative paths (`./style.css`, `./app.js`) so the site works correctly on GitHub Pages project sites (e.g. `username.github.io/repo-name/`).
2. **`style.css`** — removed the `@import "tailwindcss";` line and unwrapped the `@layer base { ... }` block. Both are Tailwind build-tool directives that only mean something to a compiler — plain browsers ignore or error on them. Your actual custom CSS rules (glass panels, LED glows, thermal label, row colors, scrollbar styling) are all preserved exactly as you had them.

`app.js` was not changed — it already only imports Supabase via a direct CDN URL (`https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm`), which works natively in any browser.

## Database setup

Your app already has a **Database Setup** guide built in — click the database/schema icon in the app (or look for the modal in `index.html` around the `sqlSchemaModal` id) to get the exact `CREATE TABLE` SQL to run once in your Supabase project's SQL Editor. It creates a single `equipment` table with a `documents` JSON column for file attachments, and an open read/write policy matching your current no-login-required design — note your Supabase URL and public key are already hardcoded in `app.js` (lines 6–7), so as long as that project exists and that table is created, the app works immediately.

## Deploying to GitHub Pages

1. Create a new GitHub repository (or use an existing one).
2. Add these three files (`index.html`, `app.js`, `style.css`) to the repository root.
3. Commit and push.
4. In your repo on GitHub: **Settings → Pages → Source** → select your branch (usually `main`) and folder `/ (root)` → **Save**.
5. Wait 1–2 minutes, then visit the URL GitHub gives you (usually `https://yourusername.github.io/your-repo-name/`).

No `npm install`, no build command, no server — GitHub Pages just serves the three files directly.

## A few things worth knowing

- **User accounts are stored in your browser's `localStorage`**, not in Supabase. This means user accounts you create are only visible on the device/browser where you created them — they won't sync across devices or be visible to other users of the site. If you want real shared multi-user login, that would need Supabase Auth wired in as a follow-up.
- **The Supabase URL and public key in `app.js` are visible to anyone who views your site's source.** This is expected for the public/anon key (it's designed to be exposed in browser code) — just make sure the Row Level Security policy on your `equipment` table matches what you actually want strangers on the internet to be able to do, since right now it's wide open (`using (true)`, matching the app's built-in schema setup guide).
- **File attachments are stored as base64 text inside the `documents` column** of each row, not in separate cloud file storage. This is simple and works, but large or many attached files will make each row (and your Supabase database size) grow quickly — fine for a moderate number of small PDFs/images, but worth knowing if you plan to attach many large files per asset.
