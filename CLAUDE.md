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

Staff roles live in the `staff_accounts` table (`user_id`, `role` admin/worker, `worker_name`), read through the `is_admin()` / `my_worker_name()` SQL functions. Each app's supabase client uses its own `auth.storageKey` (default for the client app, `hurbil-admin-auth`, `hurbil-worker-auth`) so logging into one page on the same origin doesn't sign the user out of another.
Shared constants are duplicated per file and must be kept in sync by hand: the worker list `W` (index/admin), service categories (`CATS`/`C`, plus `SUBS` subcategories in admin), and `TEAM_ID` (`00000000-0000-0000-0000-000000000001`, the pseudo-user for team chat messages).

## Data model (Supabase tables)

- `requests`: `{ id, user_id, data }`. Almost everything lives in the JSON `data` column (status `st`, worker `w`, sessions `ses`, `pin`/`pinOut`, rating `rate`, bono hours `hTot`, `joinMode` `solo`/`friend`/`group_open` (legacy `open` is still handled but no longer offered), `int` for people asking to join). Updates replace the whole `data` blob (`update({ data: R }).eq('id', R.id)`), so read-modify-write races between apps are possible.
- `plans`: `{ id (string), data }`, written with `upsert`. Plan proposal state is in `data.prop.st` (`sent`/`accepted`/`cancelled`/`expired`, …).
- `profiles`, `follows` (`follower_id`, `following_id`, `status` pending/accepted), `direct_messages` (`sender_id`, `receiver_id`, `text`, numeric `id` used for unread tracking).
- Request status flow: `pending` → `accepted`/`rejected` → `assigned` → `ongoing` → `done` (also `cancelled`/`expired` on the client side).

## Database security (RLS)

All tables have RLS on; the anon key alone can read nothing. Never loosen a policy to make a feature work: if a client must change a row it does not own, add a `security definer` RPC (with `set search_path = ''`, `revoke ... from public, anon`, `grant ... to authenticated`) that checks `auth.uid()` and changes only the caller's part. Rows are owned via `requests.user_id`, `plans.data->>'ownerId'` and, for stories (plan ids starting `story_`), `data->>'uid'`.

- `direct_messages`: read own (sender or receiver) or admin; insert only as yourself. No update/delete.
- `follows`: read/delete own rows; insert only as follower with `status = 'pending'`; only the followed user may update, and only the `status` column (column grant). The table has no `id` column: address rows by `follower_id` + `following_id`.
- `profiles`: each user reads/writes only their own row (admin reads all). Other users' public card (id, name, username, avatar) comes from `rpc('list_public_profiles')`.
- `plans`: visible to the owner, `accU`/`accUs`/`invitedIds`/`int` members and the owner's friends (`is_friend()`, accepted follow in either direction); stories to their author and friends. Only the owner writes or deletes. Others use `plan_set_interest`, `plan_answer_invite` (the server generates PINs via the internal `_new_pin`) and `plan_add_message`.
- `requests`: visible to the owner, companions (`companionId`/`companions`), `int` members and, if `st = 'pending'` and `joinMode = 'open'`, the owner's friends. Only the owner writes or deletes; joining someone else's open request goes through `request_set_interest`.
- Triggers `protect_request_fields` / `protect_plan_fields` stop non-admin clients from changing admin/worker fields (`st`, `w`, `startedAt`, `endedAt`, `doneAt`, existing `pin`/`pinOut`, `wWorker`, `wSt`, admin `prop.st` values). New requests are forced to `st: 'pending', w: ''`.
- Old tables and functions (`solicitudes`, `hurbil_*`, `Hurbil`, `staff_secrets`, `verify_staff_pin`, `validate_hurbil_pin`) were moved to the unexposed `papelera` schema.

## Client app architecture (`index.html`)

- **State**: one global `db` object persisted to `localStorage['hurbil3']` (see `seed()` for its shape). `save()` writes it locally and upserts the user's profile. Other localStorage keys: `hurbil_seen_by` (per-conversation last seen DM id; `hurbil_seen_dm` is the legacy fallback), `hurbil_notif_dm`, `hurbil_req_states` (used to detect status changes for notifications).
- **Sync**: `syncCloud()` polls Supabase every 4 s and merges profiles, follows, DMs, requests and plans into `db`. Admin polls every 5 s, workers every 4 s. All three skip re-rendering while the user is interacting (`isUserTyping`/`isTyping`, plus a 4 s `userBusyUntil` window set on pointerdown/focus/input) so polling does not wipe out inputs.
- **Rendering**: string-template views (`home`, `help`, `reqs`, `comm`, `team`, `prof`, plus modals `chat` (WhatsApp-style: a conversation list, then a full-screen conversation), `sos`, `storyModal`) are written into `#hd`, `#app`, `#fab` and `#md` by `render()`. Navigation uses the global `route`; the modal uses `md`. `upd()` does partial updates (button enabled state, warnings) without a full re-render. Always run user data through `esc()` when interpolating.
- **Events**: one delegated `document` click handler dispatches on `data-a` (action) / `data-v` (value) / `data-id` attributes. New interactions should add a `data-a` branch there, not inline handlers.
- **i18n**: `_('es text', 'eu text')` picks by `db.lang`. Every user-facing string in `index.html` needs both languages. Plan titles and times can be `{es, eu}` objects.
- **Accessibility settings** in `db`: `fs` (font size index), `hc` (high contrast), `easy` (simplified mode), and text-to-speech buttons (`S()`).

## Service worker

`sw.js` is intentionally a self-unregistering kill-switch, and the pages also unregister any existing service workers on load. There is no offline caching, so changes to the HTML go live without users having to clear a cache.

## Versioning and deploys

`index.html` has `const APP_V = NN;`, shown in the header as "Bilbao · vNN". Bump it on every published change to the client app: `checkAppUpdate()` fetches the live page without cache on open, when the tab becomes visible again and every 5 minutes, and reloads with `?v=NN` when the live `APP_V` is higher. That is how iPhones and installed web apps pick up new versions. `admin.html` and `trabajadores.html` have their own `APP_V` and the same check (shown as "vNN" in their headers): bump the one in each file you change. GitHub Pages serves `main`; changes are live about a minute after pushing.

## Gotchas

- A click handler that ends with `return` must call `render()` itself if it changed state: right after a click, `userBusyUntil` stops `syncCloud()` from re-rendering, so the screen would not update.
- File inputs must not live inside re-rendered markup while the picker is open (iOS hands the file to the detached element). The profile photo uses a persistent `#avfile` input outside `#app`, opened by a `<label for="avfile">`; the click handler ignores `input[type=file]`.
- Chat (`md = 'chat'`): `mt` is `'list'` (conversation list), `'team'` or `'friends'` (with `dmUser`). Mark a conversation read with `markSeen(peerId)`.
