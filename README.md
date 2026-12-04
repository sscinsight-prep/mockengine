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
- **Auth:** Google login only — "Continue with Google" button, and
  **login is mandatory** (Dec 2026): the app opens on a full-screen
  login gate and there is no guest mode any more. Login uses Google
  Identity Services on the same page (ID-token flow: GIS popup shows
  the app name "MockEngine", then the ID token is exchanged for a
  Supabase session via `signInWithIdToken` with a nonce). The user
  never leaves the app page — no Supabase redirect, no Supabase domain
  shown, no post-login 404. (The earlier `signInWithOAuth` redirect
  flow was removed Dec 2026 because Google showed "to continue to
  mhjjdqfunazqkbwkxrik.supabase.co" and login ended on a GitHub Pages
  404.) The logged-in Google name/email shows on the Account screen
  and Home strip, with Logout (logout returns to the login gate).
- **Admin, allowlist and subscription (Dec 2026):** after Google
  login — and before the device-binding claim — the app calls
  `is_allowed()` (SECURITY DEFINER RPC, email taken from the caller's
  JWT). If the Gmail is not on the allowlist, the user sees only a
  subscription screen with their Gmail and a WhatsApp button to the
  owner's number (+91 79801 43221, prefilled Bengali message "I want
  to take a subscription for this application", including their Gmail)
  plus Logout; their device is never claimed, so a later granted Gmail
  is never blocked by an earlier unregistered attempt. Tables
  `public.admins` (email PK) and `public.allowed_users` (email PK,
  note, added_by, created_at), RLS on, no direct table access — only
  SECURITY DEFINER functions `is_admin()`, `is_allowed()`,
  `list_allowed()`, `add_allowed(email, note)`, `remove_allowed(email)`
  (all EXECUTE-granted to `authenticated`). Admins:
  `titir95biplab@gmail.com` (owner) and `sscinsightbengali@gmail.com`.
  Admins get an **Admin Panel** on the Account screen (list allowed
  users with count, add a Gmail, remove a Gmail behind a confirm
  modal). Seeded allowed users: the owner's 5 Gmails plus
  `ddyutimala@gmail.com` (teacher). Owner flow: student pays on
  WhatsApp → owner adds their Gmail in the Admin Panel → student logs
  in with that Gmail and gets instant access.
- **Payments and earnings analytics (Dec 2026):** table
  `public.payments` (id uuid PK, email, amount numeric, currency
  'INR', paid_at, note, added_by, created_at), RLS on, no direct
  table access — only SECURITY DEFINER functions, admin-only:
  `add_allowed(email, note, amount, paid_at)` records a payment row
  when amount > 0; `record_payment(email, amount, paid_at, note)`
  for renewals; `list_payments(limit)` newest first;
  `payment_summary()` returns total / today / last 7 days / last 30
  days amounts and counts (day boundaries in Asia/Kolkata);
  `payment_range(from, to)` returns total + count for a custom date
  range. The Admin Panel shows the earnings cards, the date-range
  lookup, and the recent-payments list (₹, Indian digit grouping).
  No payments existed before Dec 2026, so analytics start from the
  first recorded payment.
- **Device binding (one account, one device at a time):** each device
  keeps a persistent random ID in localStorage (`mockengine_device_id`).
  Table `public.device_bindings` (`device_id` PK, `user_id`, `email`,
  `last_seen`, `created_at`, RLS: own row only) + function
  `public.claim_device(device_id, user_id, email)` returning
  `ok` / `device_taken` / `user_has_device`. After Google login and on
  app start the app claims the device: if the device is already bound
  to another Google account the user is signed out with a message to
  contact the admin for a Gmail change; if the account is already
  active on another device the user is signed out and must log out
  there first (or ask the admin). Logout deletes the user's binding
  row, freeing both the device and the account. **Admin resets** (owner
  only, in the Supabase dashboard): to free a device or move an account,
  delete its row in Table Editor > device_bindings; to change a
  student's Gmail, change the email in Authentication > Users (the
  student then logs in with the new Google account).
- **Google provider setup:** Google Cloud project "MockEngine Drive
  Backup" (`decoded-app-516617-r4`), OAuth client "MockEngine Web"
  (Client ID `984862901791-2rmcl8ree21qdutm8gn7rprk2jbaf8dj.apps.googleusercontent.com`)
  with Authorized JavaScript origin `https://sscinsight-prep.github.io`
  and redirect URI `https://mhjjdqfunazqkbwkxrik.supabase.co/auth/v1/callback`;
  the same client is used for Drive backup sign-in (GIS token flow,
  `drive.file` scope — no client secret used there). The Supabase
  Google provider holds the client secret (created via rotation Dec 2026;
  never stored in this repo). Supabase Auth Site URL / Redirect URLs must
  include `https://sscinsight-prep.github.io/mockengine/` so Google login
  returns to the app.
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

## Backup — Google Drive (auto backup)

- Each student's own Google Drive holds their backup (like WhatsApp chat
  backup): the app signs the student in with Google (Google Identity
  Services, `drive.file` scope — the app can only touch files it created)
  and uploads the whole app state as `mockengine-backup.json` into a
  "MockEngine Backup" folder (created if missing, same file updated —
  no duplicates); auto backup at most once every 24 hours after saves,
  plus a manual "Backup now" and "Restore from Drive" (validates the
  backup before applying, asks for confirmation, mirrors to Supabase).
  The Drive access token lives only in memory, never in localStorage.
- **Google Cloud project:** "MockEngine Drive Backup" (`decoded-app-516617-r4`)
  — Drive API enabled, OAuth consent screen (External, Testing mode,
  app name "MockEngine"), OAuth web client (see Auth above). The OAuth
  **Client ID** (public identifier) is embedded in `index.html`.
  Note: Testing mode means only added test users can sign in until the
  app is published/verified — add student emails as test users in the
  consent screen, or publish the app, before rolling Drive backup out
  to all students.
- **Manual backup also exists:** the app can export the whole state as a
  `.json` file and import it back, no Google setup needed.

## PWA — installable app

The app is a Progressive Web App: `manifest.json`, `sw.js` (versioned
cache `mockengine-v1`) and the icons (`icon-192.png`, `icon-512.png`,
`icon-512-maskable.png`, built from the in-app book+tick SVG logo) sit
next to `index.html` in the repo root, referenced with relative paths.
An "Install App" button (Home + Account) shows only while the app is
installable and not yet installed — `beforeinstallprompt` on
Android/Chrome, Share → Add to Home Screen instructions on iOS — and
hides on `appinstalled` and in standalone display mode. **When pushing
a change, bump the `CACHE` version in `sw.js`** so installed apps pick
up the new shell instead of serving the old cached one. The Drive
backup copy is HTML-only; PWA files live only in this repo.

## Deploying a change

1. Edit `index.html` (it is the whole app — there is no build step).
2. Commit + push to `main` — GitHub Pages redeploys automatically,
   same live link. Push `manifest.json`, `sw.js` and the icons together
   with `index.html` whenever any of them changes.
3. Also replace the backup copy in Google Drive folder "MockEngine"
   (file `book-to-mock-test-app.html`, same file ID on every update):
   https://drive.google.com/drive/folders/1u1pwidVkVT4cX6oNcz3OCm1P3kPjXRaX
   (Drive is storage/backup only — it does not serve the HTML as a live app.)

## Notes for another agent picking this up

- The app is one self-contained HTML file; do not split it without asking
  the owner. Keep the Purple Pulse UI, the trilingual system, and the
  mandatory-login + allowlist behaviour intact (there is no guest mode).
- Never add an "AI verification / disclaimer" box to study materials and
  never change the owner's branding; those rules live in the owner's
  notes, not in this repo.
- The owner's accounts (GitHub, Supabase via GitHub, Google Cloud, Google
  Drive) are his own — you will need him to sign in, as Muse did via
  browser takeover / secure login cards. No passwords or secret keys are
  stored in this repo, in chat history, or in Muse's memory.
