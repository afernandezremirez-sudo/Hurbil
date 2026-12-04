# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Hurbil ("Siempre cerca de ti") is a Bilbao-based companion/help service app for older people, built as three standalone, no-build static HTML pages backed by Supabase. UI text is in Spanish, with Basque (euskara) in the client app.

There is no build step, package manager, linter, or test suite. Each page is a single self-contained HTML file with inline CSS and JS. To try it locally, serve the folder statically (e.g. `python -m http.server`), but note that absolute paths assume the site is served under `/Hurbil/` (GitHub Pages project site for `afernandezremirez-sudo/Hurbil`), so manifests, icons and notification URLs only resolve correctly there.

## The three apps

All three share one Supabase project (`SB_URL` / anon `SB_KEY` duplicated at the top of each file's script) and each has its own PWA manifest.

- **`index.html`**: client app (`manifest.json`). Users sign up/in with Supabase Auth (email+password), request help services, buy/use hour bundles ("bonos"), create shared "plans" with followed users, follow others, DM, post stories, and chat with the team. Loads `@supabase/supabase-js@2` from CDN.
- **`admin.html`**: staff panel (`manifest-admin.json`). Staff sign in with a real Supabase Auth account (email+password); access is granted only if `sb.rpc('is_admin')` returns true. Accepts/rejects requests and plans, assigns workers, generates the entry/exit PINs, and chats with users as the team (team messages go through `sb.rpc('send_team_message')`, which checks `is_admin()`; the client app always sends DMs as the user themselves).
- **`trabajadores.html`**: worker app (`manifest-work.json`). Workers sign in with their own Supabase Auth account; their display name comes from `sb.rpc('my_worker_name')`, which must match the names in admin's `W` list because assignments are matched by name (`r.w` / `p.wWorker`). The worker app never reads tables directly: `sb.rpc('worker_my_visits')` returns only that worker's requests/plans with `pin`/`pinOut` stripped (plans get a `hasPin` flag instead), and `sb.rpc('worker_check_pin', { p_kind, p_id, p_which, p_pin })` verifies the entry PIN (`pin`) or exit PIN (`pinOut`) server-side, moves status to `ongoing` / `done` (requests: `st`; plans: `wSt`), and blocks a worker after 5 wrong PINs in 10 minutes (`pin_failures` table).

Staff roles live in the `staff_accounts` table (`user_id`, `role` admin/worker, `worker_name`), read through the `is_admin()` / `my_worker_name()` SQL functions. Each app's supabase client uses its own `auth.storageKey` (default for the client app, `hurbil-admin-auth`, `hurbil-worker-auth`) so logging into one page on the same origin doesn't sign the user out of another. The old `verify_staff_pin` RPC is no longer used by the pages.

Shared constants are duplicated per file and must be kept in sync by hand: the worker list `W` (index/admin), service categories (`CATS`/`C`, plus `SUBS` subcategories in admin), and `TEAM_ID` (`00000000-0000-0000-0000-000000000001`, the pseudo-user for team chat messages).

## Data model (Supabase tables)

- `requests`: `{ id, user_id, data }`. Almost everything lives in the JSON `data` column (status `st`, worker `w`, sessions `ses`, `pin`/`pinOut`, rating `rate`, bono hours `hTot`, `joinMode`/`int` for open group requests). Updates replace the whole `data` blob (`update({ data: R }).eq('id', R.id)`), so read-modify-write races between apps are possible.
- `plans`: `{ id (string), data }`, written with `upsert`. Plan proposal state is in `data.prop.st` (`sent`/`accepted`/`cancelled`/`expired`, …).
- `profiles`, `follows` (`follower_id`, `following_id`, `status` pending/accepted), `direct_messages` (`sender_id`, `receiver_id`, `text`, numeric `id` used for unread tracking).
- Request status flow: `pending` → `accepted`/`rejected` → `assigned` → `ongoing` → `done` (also `cancelled`/`expired` on the client side).

## Client app architecture (`index.html`)

- **State**: one global `db` object persisted to `localStorage['hurbil3']` (see `seed()` for its shape). `save()` writes it locally and upserts the user's profile. Other localStorage keys: `hurbil_seen_dm`, `hurbil_notif_dm`, `hurbil_req_states` (used to detect status changes for notifications).
- **Sync**: `syncCloud()` polls Supabase every 4 s and merges profiles, follows, DMs, requests and plans into `db`. Admin polls every 5 s, workers every 4 s. All three skip re-rendering while the user is interacting (`isUserTyping`/`isTyping`, plus a 4 s `userBusyUntil` window set on pointerdown/focus/input) so polling does not wipe out inputs.
- **Rendering**: string-template views (`home`, `help`, `reqs`, `comm`, `team`, `prof`, plus modals `chat`, `sos`, `storyModal`) are written into `#hd`, `#app`, `#fab` and `#md` by `render()`. Navigation uses the global `route`; the modal uses `md`. `upd()` does partial updates (button enabled state, warnings) without a full re-render. Always run user data through `esc()` when interpolating.
- **Events**: one delegated `document` click handler dispatches on `data-a` (action) / `data-v` (value) / `data-id` attributes. New interactions should add a `data-a` branch there, not inline handlers.
- **i18n**: `_('es text', 'eu text')` picks by `db.lang`. Every user-facing string in `index.html` needs both languages. Plan titles and times can be `{es, eu}` objects.
- **Accessibility settings** in `db`: `fs` (font size index), `hc` (high contrast), `easy` (simplified mode), and text-to-speech buttons (`S()`).

## Service worker

`sw.js` is intentionally a self-unregistering kill-switch, and the pages also unregister any existing service workers on load. There is no offline caching, so changes to the HTML go live without users having to clear a cache.
