# 🚀 Rokillion

**Rokillion** is a zero-account, zero-leak rarity trivia web game where players answer 7 prompts (25 seconds each) and rarer answers launch a rocket higher into space (`0m` to `7,800m`+).

Includes **Daily Launch**, **Endless Flight**, **Flight Archive**, **Hot Rocket** (2–6 player live multiplayer), a free Blooket/Quizizz-style **Pilot Avatar Customizer**, anti-cheat telemetry, and a hidden **Mission Control Admin Dossier**.

---

## 📁 Flat Root Structure

Every file lives in the root directory for zero-friction GitHub Pages hosting:

- `.nojekyll` — prevents GitHub Pages from stripping assets via Jekyll
- `index.html` — complete single-page app (HTML, CSS, inline SVG rocket/fire/pilot sprites, Web Audio synth, and frontend logic — **zero hardcoded answers**)
- `schema.sql` — idempotent Supabase PostgreSQL schema, RLS lockdown, server-side answer judging RPCs (`check_answer`), anti-cheat scoring, Hot Rocket multiplayer, and Admin RPCs
- `seed_prompts.sql` — private seed database (42 modern-era & creative prompts with 250+ tiered answers each). **Run this in Supabase SQL Editor and do NOT push it to a public GitHub repo.**
- `README.md` — this deployment guide

---

## 🗄️ 1. Supabase Setup

1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New Query**, paste and run `schema.sql`.
3. Open another query, paste and run `seed_prompts.sql` (this populates `prompt_pool` and pre-generates recent `daily_prompts` for Daily Launch & Flight Archive).
4. **Change the default Admin password** (default is `rokillion-admin`) by running:
   ```sql
   UPDATE public.admin_cfg
   SET v = extensions.crypt('YOUR-STRONG-PASSWORD', extensions.gen_salt('bf'))
   WHERE k = 'pw_hash';
   ```
5. Copy your **Project URL** and **Anon (public) Key** from **Project Settings → API**.

---

## 🌐 2. GitHub Pages Deployment

1. Open `index.html` and set `DEFAULT_SB_URL` and `DEFAULT_SB_KEY` near the top of the `<script>` tag:
   ```js
   const DEFAULT_SB_URL = 'https://YOUR-PROJECT.supabase.co';
   const DEFAULT_SB_KEY = 'YOUR-SUPABASE-ANON-KEY';
   ```
2. Push `.nojekyll`, `index.html`, `schema.sql`, and `README.md` to your GitHub repository (keep `seed_prompts.sql` local/private so players cannot read the answer tiers!).
3. In GitHub, go to **Settings → Pages → Build and deployment**, select **Deploy from a branch** (`main` / `/ (root)`), and save.

---

## 🕵️ Hidden Controls

- **Admin Dossier:** Tap/click the **Launch Control Tower clock** 5 times on the launchpad.
- **Local Daily Reset (Testing):** Tap/click the **launchpad flagpole** 3 times to clear your local browser's daily run state.
