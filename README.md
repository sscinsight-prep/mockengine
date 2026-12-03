# MockEngine

Turn book pages into digital mock tests — by SSC Insight Bengali.

- **Live app:** https://sscinsight-prep.github.io/mockengine/
- **Repo:** https://github.com/sscinsight-prep/mockengine (public, branch `main`, Pages deploys from `/`)

## What this is

A single-file web app (`index.html`, ~300 KB). Students create a test
(subject, chapter, book, optional page), photograph a book page, free-form
crop it, share it with a prepared prompt to ChatGPT/Gemini, paste the AI's
JSON reply back and Compile it into a timed mock test. Features: negative
marking (1/4, on by default), retakes, last attempt + solutions saved,
Revision Bank (wrong/skipped questions, no negative marking), Performance
Dashboard (interactive analytics), Full Mock Builder (incl. one-tap WBPSC
Clerkship preset: English 30 + GS 40 + Arithmetic 30, 90 min), trilingual
UI and test languages (Bengali / English / Hindi and combinations).

- **UI:** "Purple Pulse" — dark background `#100D20`, violet `#8B5CF6`,
  fonts Hind Siliguri + Inter.
- **Branding:** header "MockEngine", subtitle "by SSC Insight Bengali".
  (Standing rule: anything for a competitive/govt job exam uses branding
  "SSC INSIGHT Bengali" by Dyutimala Datta.)
- **Local data:** everything is stored in the browser's localStorage,
  key `bookToMockTestApp_v1`. A 5-question Profit & Loss demo test is
  included.

## Backend — Supabase (free tier)

- **Project:** `mockengine`, Free plan, region South Asia (Mumbai) `ap-south-1`
- **Project ID:** `mhjjdqfunazqkbwkxrik`
- **Project URL:** https://mhjjdqfunazqkbwkxrik.supabase.co
- **Dashboard:** https://supabase.com/dashboard/project/mhjjdqfunazqkbwkxrik
- **Owner account:** GitHub `sscinsight-prep` / `sscinsightbengali@gmail.com`
  (Supabase sign-in offers no Google button — sign in with GitHub),
  organisation "sscinsight-prep's Org" (Free).
- **Auth:** email + password sign-up/login inside the app (name on sign-up).
  Guest mode works fully offline without login.
- **Sync table:** `public.user_data` — `user_id uuid` (PK, references
  `auth.users`), `data jsonb` (the whole app state, same JSON as the
  localStorage key), `updated_at timestamptz`. Row Level Security is ON,
  policy "Users manage own data" (`auth.uid() = user_id`) — each user only
  ever reads/writes their own row. The app upserts its state ~2s after
  every save; on login the newer copy (cloud vs local) wins, and existing
  local data migrates to an empty/older cloud on first login.
- **Keys:** the Supabase anon (publishable) key is embedded in `index.html`
  — it is designed to be public. The **service_role key and the database
  password are NOT in this repo**; they live only in the Supabase
  dashboard (Settings > API / Settings > Database — the DB password can
  be reset from the dashboard if ever needed).
- **Free-tier limits (approx.):** 500 MB database, 50,000 monthly active
  users, 1 GB file storage. One student's whole state is typically
  10–50 KB per test, so the free tier covers thousands of students.

## Backup — Google Drive (auto backup, in progress)

- Each student's own Google Drive holds their backup (like WhatsApp chat
  backup): the app signs the student in with Google (Google Identity
  Services, `drive.file` scope — the app can only touch files it created)
  and uploads the whole app state as a JSON backup file; restore happens
  inside the app from the latest backup.
- **Google Cloud project:** "MockEngine Drive Backup" (setup in progress,
  Dec 2026) — Drive API enabled, OAuth consent screen (External, app name
  "MockEngine"), OAuth web client with Authorized JavaScript origin
  `https://sscinsight-prep.github.io`. The OAuth **Client ID** (public
  identifier) is embedded in `index.html` once configured. No client
  secret is used or stored anywhere.
- **Manual backup also exists:** the app can export the whole state as a
  `.json` file and import it back, no Google setup needed.

## Deploying a change

1. Edit `index.html` (it is the whole app — there is no build step).
2. Commit + push to `main` — GitHub Pages redeploys automatically,
   same live link.
3. Also replace the backup copy in Google Drive folder "MockEngine"
   (file `book-to-mock-test-app.html`, same file ID on every update):
   https://drive.google.com/drive/folders/1u1pwidVkVT4cX6oNcz3OCm1P3kPjXRaX
   (Drive is storage/backup only — it does not serve the HTML as a live app.)

## Notes for another agent picking this up

- The app is one self-contained HTML file; do not split it without asking
  the owner. Keep the Purple Pulse UI, the trilingual system, and the
  guest-mode/offline behaviour intact.
- Never add an "AI verification / disclaimer" box to study materials and
  never change the owner's branding; those rules live in the owner's
  notes, not in this repo.
- The owner's accounts (GitHub, Supabase via GitHub, Google Cloud, Google
  Drive) are his own — you will need him to sign in, as Muse did via
  browser takeover / secure login cards. No passwords or secret keys are
  stored in this repo, in chat history, or in Muse's memory.
