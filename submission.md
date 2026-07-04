# Mixtape — Project 5 Submission

## AI Usage

I used an AI coding assistant (Claude Code) throughout this project. Below is a specific
account of how I used it and what it helped me understand.

**Understanding the codebase.** I asked the assistant to read the whole repo and produce
the codebase map that follows this section — the role of each file, the data model, and
the request→route→service→model flow. Concretely I had it **trace** two end-to-end paths
for me: how adding a song to a playlist produces a notification (and that the notification
is sent to `song.shared_by`, the original sharer, not the actor), and how a `POST /listen`
turns into both a streak update and an entry in the "listening now" feed. That tracing is
what made the app's **three-layer pattern** click for me: routes are thin, all logic lives
in `services/`, and `ValueError` is the single error-signaling convention between layers.
I also asked it to **summarize** the patterns worth knowing before debugging — e.g. that
`ListeningEvent` is an append-only log and streaks/feeds are *derived* from it, and that
playlist ordering lives in the `playlist_entries.position` join column.

**Locating the brief.** I asked where the "Project 5 brief" referenced in the README was;
the assistant searched the repo and confirmed it isn't checked in (only two README
mentions), so I knew to look for it in the course materials rather than the repo.

**Reproducing and root-causing the bugs.** For each bug I had the assistant help me
**explain** the exact trigger before writing any fix — what input, sequence, or data
condition surfaces the behavior. This corrected two things I would have gotten wrong on my
own: (1) for the streak bug it explained that the reset is a *day-of-week* condition
(`weekday() != 6` only fires on Sundays), and that today's date happens to be a Saturday so
the bug is silent most of the week; (2) for the feed bug, my first reproduction used the
wrong user (nova), and the assistant showed via a side-by-side 24h-vs-30min query that the
per-friend dedup *masks* the bug for nova and it only surfaces for kenji/darius/simone —
so I fixed the reproduction steps.

**Implementing and verifying fixes.** I directed the fixes for Issues #1–#3 and had the
assistant apply them and run the checks: `pytest` for the streak and search bugs, and a
functional seed-and-query check for the feed bug (which has no automated test). It also ran
the full suite so I could confirm the only remaining failures are the untouched Bug #5
playlist tests.

**Checking my own document.** Finally, I asked the assistant to verify this doc's Root
Cause Analysis entries against the required five-field format; it caught that I was missing
the "how I found the root cause" field entirely and that my reproduction notes had blended
in root-cause reasoning, and I had it restructure the entries accordingly.

What stayed mine: deciding which three bugs to fix, choosing the 30-minute "listening now"
window, and reviewing/approving every code change and explanation above.

---

# Codebase Map

Mixtape is a small Flask + SQLAlchemy REST API for a social music app. Friends share
songs, rate them, build collaborative playlists, get notified about interactions, keep
listening streaks, and see what their friends are playing right now. There is no
frontend — every feature is a JSON endpoint.

The codebase is organized in three horizontal layers:

```
HTTP request
   │
   ▼
routes/*      ← Flask blueprints: parse the request, call a service, jsonify the result
   │
   ▼
services/*    ← business logic: all the real work happens here
   │
   ▼
models.py     ← SQLAlchemy ORM models + association tables (the data layer)
   │
   ▼
SQLite (mixtape.db)
```

The rule enforced throughout: **routes never touch the database directly** (with one
small exception, noted below). They delegate to a service, translate any `ValueError`
into an HTTP error, and serialize. All domain logic lives in `services/`.

---

## Main files

### Application wiring

| File | Responsibility |
|------|----------------|
| [app.py](app.py) | The Flask **application factory** (`create_app`). Configures the SQLite database URI, initializes the shared `db = SQLAlchemy()` object, registers the four blueprints under their URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. `db` is defined here and imported everywhere else. |
| [models.py](models.py) | Every database entity. See the data model below. Also defines three association tables (`friendships`, `song_tags`, `playlist_entries`) and the `to_dict()` serializers used by the routes. |
| [seed_data.py](seed_data.py) | Standalone script (`python seed_data.py`) that drops and recreates all tables, then populates 5 users, 25 songs (with 0 / 1 / 3+ tags), 3 playlists, friendships, listening events (recent + old), streak state, and one sample notification. The comments in this file are deliberately shaped to expose the tracked bugs. |
| [requirements.txt](requirements.txt) | Dependencies (Flask, Flask-SQLAlchemy, pytest). |

### Routes (`routes/`) — the HTTP layer

Each file is a Flask `Blueprint`. Routes are thin: read params/JSON body, validate
presence, call a service, and map exceptions to status codes.

| File | Endpoints | Calls into |
|------|-----------|-----------|
| [routes/songs.py](routes/songs.py) | `GET /songs/search`, `GET /songs/<id>`, `POST /songs/<id>/rate`, `POST /songs/<id>/listen` | `search_service`, `notification_service` (rate), `streak_service` (listen) |
| [routes/playlists.py](routes/playlists.py) | `POST /playlists/`, `GET /playlists/<id>`, `GET /playlists/<id>/songs`, `POST /playlists/<id>/songs` | `playlist_service`, `notification_service` (add song) |
| [routes/users.py](routes/users.py) | `GET /users/<id>`, `GET /users/<id>/streak`, `GET /users/<id>/notifications`, `POST /users/notifications/<id>/read` | `streak_service`, `notification_service`. **The one route that touches the DB directly** — `get_user` does `db.session.get(User, ...)` rather than going through a service. |
| [routes/feed.py](routes/feed.py) | `GET /feed/<id>/listening-now`, `GET /feed/<id>/activity` | `feed_service` |

### Services (`services/`) — the logic layer

This is where the app actually lives. Note that responsibility is grouped by *feature*,
not by *model* — e.g. rating a song and adding to a playlist both live in
`notification_service` because both produce notifications, even though rating writes to
the `Rating` table.

| File | Key functions | What it does |
|------|--------------|--------------|
| [services/streak_service.py](services/streak_service.py) | `record_listening_event`, `update_listening_streak`, `get_streak` | Records a listen and advances the consecutive-day streak (increment if listened yesterday, reset to 1 if a day was skipped). |
| [services/feed_service.py](services/feed_service.py) | `get_friends_listening_now`, `get_activity_feed` | "Listening now" filters friends' listening events to a recent time window; "activity" returns the most recent N events unfiltered. Both deduplicate/serialize friend + song. |
| [services/search_service.py](services/search_service.py) | `search_songs`, `get_song` | Case-insensitive `ILIKE` search over song title/artist, joined against tags. |
| [services/notification_service.py](services/notification_service.py) | `create_notification`, `add_to_playlist`, `rate_song`, `get_notifications`, `mark_as_read` | Central helper `create_notification` plus the two write actions that should notify the song's owner: adding to a playlist and rating. |
| [services/playlist_service.py](services/playlist_service.py) | `create_playlist`, `get_playlist_songs`, `get_playlist`, `get_user_playlists` | Playlist CRUD-ish reads. `get_playlist_songs` returns entries ordered by `position`. |

### Tests (`tests/`)

`pytest` unit tests exercising the service layer directly (not through HTTP):
[test_streaks.py](tests/test_streaks.py), [test_search.py](tests/test_search.py),
[test_playlists.py](tests/test_playlists.py).

---

## The data model

All primary keys are string UUIDs (`generate_uuid()`). Timestamps default to timezone-
aware UTC.

**Core entities** (`models.py`):

- **User** — `username`, `email`, `listening_streak`, `last_listened_at`. Has a
  self-referential many-to-many `friends` relationship through the `friendships` table.
- **Song** — `title`, `artist`, `album`, `genre`, `shared_by` (FK → User), `share_note`.
- **Tag** — a name; linked to songs many-to-many.
- **ListeningEvent** — one row per listen (`user_id`, `song_id`, `listened_at`). This is
  the raw event stream that feeds both streaks and the feed.
- **Rating** — a user's 1–5 score for a song, with a `UniqueConstraint(user_id, song_id)`
  so a user has at most one rating per song.
- **Playlist** — `name`, `created_by`, `is_collaborative`.
- **Notification** — `user_id` (recipient), `notification_type`, `body`, `read`.

**Association tables:**

- `friendships` — symmetric user↔user (seed inserts both directions).
- `song_tags` — song↔tag.
- `playlist_entries` — playlist↔song, carrying extra columns: `position` (ordering),
  `added_by`, `added_at`.

Relationships worth knowing: `User.shared_songs`, `Song.ratings`,
`Song.listening_events`, `Playlist.songs` (via `playlist_entries`).

---

## Data flow — worked examples

### 1. Adding a song to a playlist → a notification

This is the clearest end-to-end path and shows how one user action fans out into a side
effect for another user.

```
POST /playlists/<playlist_id>/songs   { "song_id": ..., "added_by": ... }
      │
      ▼
routes/playlists.py :: add_song()
      │  validates song_id + added_by are present
      ▼
notification_service.add_to_playlist(playlist_id, song_id, added_by)
      │  1. load Song, User (adder), Playlist — raise ValueError if any missing
      │  2. if song not already in playlist.songs → append + commit
      │  3. if song.shared_by != added_by:  (don't notify yourself)
      ▼
notification_service.create_notification(
        user_id = song.shared_by,          ← the notification goes to the SHARER
        notification_type = "song_added_to_playlist",
        body = "<adder> added your song '<title>' to the playlist '<name>'.")
      │
      ▼
Notification row committed to DB
```

The recipient later reads it:

```
GET /users/<sharer_id>/notifications  →  routes/users.py :: notifications()
   →  notification_service.get_notifications(user_id, unread_only=?)
   →  Notification rows for that user, newest first, serialized via to_dict()
```

The key design idea: **the notification is targeted at `song.shared_by`, not the actor.**
The person who shared the song is told when someone else interacts with it. Rating a song
(`POST /songs/<id>/rate` → `rate_song`) is meant to follow the exact same pattern —
notify the sharer — which makes `notification_service` the natural home for both actions.

### 2. Listening to a song → streak update

```
POST /songs/<song_id>/listen   { "user_id": ... }
      │
      ▼
routes/songs.py :: listen()
      │
      ▼
streak_service.record_listening_event(user_id, song_id)
      │  1. load User (ValueError if missing)
      │  2. create ListeningEvent(now)
      │  3. update_listening_streak(user, now):
      │       - no prior listen        → streak = 1
      │       - already listened today → no change
      │       - listened yesterday     → streak += 1
      │       - gap > 1 day            → streak = 1
      │  4. commit
      ▼
ListeningEvent returned, streak persisted on the User row
```

That same `ListeningEvent` stream is what `feed_service.get_friends_listening_now` later
queries (filtered to a recent window and restricted to the caller's friends) to build the
"Friends Listening Now" feed. So a single write — the listen event — feeds three separate
read features: the user's streak, the live feed, and the activity feed.

---

## Patterns in how the app is organized

1. **Strict three-layer separation.** routes → services → models. Routes are
   deliberately dumb; all logic is in services. The only crack in this rule is
   `routes/users.py::get_user`, which reads the DB directly instead of via a service.

2. **`ValueError` as the universal "not found / bad input" signal.** Services raise
   `ValueError` with a human-readable message; every route wraps its service call in
   `try/except ValueError` and returns `404` (for lookups) or `400` (for bad input) with
   `{"error": str(e)}`. This is the app's entire error-handling convention.

3. **Shared `db` singleton via the app factory.** `db` is created in `app.py` and imported
   by every model and service. `create_app` allows a `config` override, which is how tests
   point at an isolated database.

4. **`to_dict()` serialization lives on the models.** Routes never hand-build JSON; they
   call `.to_dict()` (or a service returns a list of dicts). This keeps the wire format in
   one place per entity.

5. **Services grouped by feature/side-effect, not by table.** The most notable case:
   `add_to_playlist` and `rate_song` both live in `notification_service` because their
   defining behavior is "notify the song's owner," even though one writes to
   `playlist_entries` and the other to `Rating`.

6. **UUID string PKs and timezone-aware UTC timestamps everywhere**, set via column
   defaults in `models.py` rather than in application code.

7. **Ordering carried in the join table.** `playlist_entries.position` (not song
   insertion order or ID) defines playlist order, and `get_playlist_songs` sorts by it.

8. **A raw event log as the source of truth.** `ListeningEvent` rows are never mutated;
   streaks and both feeds are all *derived* by querying that append-only stream. Denormalized
   fields like `User.listening_streak` and `User.last_listened_at` are caches computed from it.

---

## Note for the bug hunt

Per the README, the five tracked issues all live in the `services/` layer
(streak, feed, search, notification, playlist). Because routes are thin pass-throughs,
any misbehaving endpoint traces directly to the single service function it calls — so the
map above doubles as a guide to where each bug must be.

---

## Root Cause Analysis

Each entry below has the five required fields: **issue number and title** (the heading),
**how I reproduced it**, **how I found the root cause**, **the root cause**, and **my fix
and side-effect check**.

### Bug #1 — My listening streak keeps resetting
- **How I reproduced it:** Before touching code I confirmed the reported behavior — a
  streak dropping to 1 even though the user listened on consecutive days.
  1. `python seed_data.py`, which seeds **darius** with `last_listened_at = now − 1 day`
     and `listening_streak = 3` (i.e. he listened yesterday).
  2. Recorded a listen for darius today: `POST /songs/<any_song_id>/listen` with body
     `{"user_id": "<darius_id>"}` (→ `record_listening_event` → `update_listening_streak`).
  3. **Observed:** on some days the streak became 4 as expected, but on others it reset to
     1. Varying only the *day the listen was recorded* flipped the outcome, which told me
     the trigger was a **date condition**, not the input data. Isolating it: calling
     `update_listening_streak(user, now)` with `now` set to a **Sunday** (and
     `last_listened_at` the day before) reliably produced the reset; every other weekday
     gave the correct increment. That day-of-week dependence is the reproducible trigger.
- **How I found the root cause:** Started from the README issue table (streak →
  `streak_service.py`) and traced the call chain the README describes:
  [routes/songs.py](routes/songs.py) `listen()` → `record_listening_event` →
  `update_listening_streak` in [services/streak_service.py](services/streak_service.py).
  I read `update_listening_streak` and walked its branches. The `days_since_last == 0` and
  `else` branches looked correct, so I focused on the consecutive-day branch:
  `elif days_since_last == 1 and today.weekday() != 6:`. The moment of confidence was
  seeing `today.weekday() != 6` — `weekday()` returns 6 for Sunday, so this clause *only*
  matters on Sundays, which is exactly the day-of-week dependence I'd isolated during
  reproduction. Nothing in the docstring's stated rules justifies a Sunday exception, so
  this was the specific cause, not just a suspicious area.
- **The root cause:** The consecutive-day increment branch carried a spurious extra
  condition, `and today.weekday() != 6`. When a user listened yesterday but the current
  day was a Sunday, the `elif` evaluated to `False`, so control fell through to the `else`
  branch and reset `listening_streak` to 1 instead of incrementing it. There is no rule
  that treats Sunday differently; a consecutive-day listen should always continue the
  streak.
- **My fix and side-effect check:** Removed the `and today.weekday() != 6` clause, leaving
  `elif days_since_last == 1:` so a listen exactly one calendar day after the previous one
  always increments, regardless of weekday. **Side-effect check:** ran `pytest
  tests/test_streaks.py` → 5/5 pass, covering the other paths this branch shares logic
  with — new user (streak = 1), same-day re-listen (no change), skipped-day (reset), and
  consecutive non-Sunday day (increment) — so the Sunday fix didn't disturb them. I also
  confirmed `record_listening_event` still creates the `ListeningEvent` row that the feed
  features read from. Full suite still green except the pre-existing Bug #5 playlist
  tests. See [services/streak_service.py](services/streak_service.py).

### Bug #2 — Friends Listening Now shows people from yesterday
- **How I reproduced it:** Confirmed that the "listening now" feed lists friends who are
  not currently listening.
  1. `python seed_data.py`, which creates "recent" events **10–20 min ago** (darius,
     simone, kenji) and "older" events at **2h, 10h, 18h, 26h, …** ago (nova has one at
     ~2h).
  2. `GET /feed/<kenji_id>/listening-now`. kenji's friends are **nova** and aaliya; nova's
     only listen is ~2h old and aaliya has none, so a correct "now" feed should be empty.
  3. **Observed:** the feed returned **nova, listening ~2h ago** — clearly not "now." To
     quantify the boundary I ran the same feed query under two windows: a 24h window
     returned `[nova]`, a 30-min window returned `[]`. That pinned the trigger to the
     **size of the recency window**.
  - Nuance I verified: querying as **nova** does *not* expose the bug, because all her
    friends also have a ~10-min event and the most-recent-per-friend dedup hides the stale
    ones. The bug only surfaces for a user (kenji/darius/simone) who follows someone whose
    single most recent listen is hours old.
- **How I found the root cause:** From the README table (feed → `feed_service.py`) I traced
  [routes/feed.py](routes/feed.py) `listening_now()` → `get_friends_listening_now` in
  [services/feed_service.py](services/feed_service.py). The function builds
  `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` and filters
  `ListeningEvent.listened_at >= cutoff`. The filter logic itself was correct, so the
  behavior had to come from the threshold value. I jumped to the module-level constant and
  found `RECENT_THRESHOLD = timedelta(hours=24)`. That was the confident moment: a literal
  24-hour window directly explains a "now" feed admitting a 2h-old event, and it matched
  the 24h-vs-30min experiment from reproduction.
- **The root cause:** `RECENT_THRESHOLD` was set to `timedelta(hours=24)`. "Listening now"
  is meant to be a near-real-time window, but a 24-hour cutoff qualifies anyone who
  listened at any point in the last day — so friends from earlier today (effectively
  "yesterday") appear. The per-friend dedup masked it whenever a friend also had a recent
  listen, which is why it looked intermittent rather than constant.
- **My fix and side-effect check:** Narrowed `RECENT_THRESHOLD` to `timedelta(minutes=30)`,
  matching the seed data's own notion of "recent" (its comments mark the ~10–20 min events
  as the ones that should appear). **Side-effect check:** there is no automated feed test,
  so I verified functionally across all five seeded users — kenji's feed is now `[]`;
  darius/simone drop their stale 2h `nova` entry but keep their genuinely-recent friend;
  nova's all-recent feed is unchanged. I also confirmed the other function in the file,
  `get_activity_feed` (which is intentionally *not* recency-filtered), was untouched and
  still returns full history. Full `pytest tests/` unchanged (same pre-existing Bug #5
  failures only). See [services/feed_service.py](services/feed_service.py).

### Bug #3 — The same song keeps showing up twice in search
- **How I reproduced it:** Confirmed that a single song can appear multiple times in one
  result set.
  1. `python seed_data.py`, whose `song_data_multi_tags` set gives several songs **3 tags
     each** — e.g. "Crown Heights Anthem" → `rap`, `hip-hop`, `boom bap`.
  2. `GET /songs/search?q=heights`.
  3. **Observed:** "Crown Heights Anthem" came back **3 times** with `count = 3`. I then
     searched a single-tag song and a no-tag song and each appeared exactly once, while a
     broad query (`q=e`) tripled every 3-tag match. The duplication scaling **exactly with
     the song's tag count** was the tell.
- **How I found the root cause:** From the README table (search → `search_service.py`) I
  traced [routes/songs.py](routes/songs.py) `search()` → `search_songs` in
  [services/search_service.py](services/search_service.py). Reading the query, the "N rows
  per song = N tags" pattern from reproduction immediately pointed at the join:
  `.outerjoin(song_tags, Song.id == song_tags.c.song_id)`. Joining a one-to-many
  association table fans out one result row per associated tag, and there was no
  `.distinct()` / `group_by` to collapse them. To be sure the join wasn't needed, I checked
  two things: the `filter` matches only `title`/`artist` (not tags), and `Song.to_dict()`
  in [models.py](models.py) reads tags from the `Song.tags` relationship, not from this
  join. That confirmed the join was both the cause of the fan-out *and* dead code.
- **The root cause:** `search_songs` performed `.outerjoin(song_tags, ...)` that served no
  purpose — the search filters only on title/artist and the response's tags come from the
  `Song.tags` relationship in `to_dict()`. Because a song has one `song_tags` row per tag,
  the join returned that song once per tag, and with no de-duplication those duplicate rows
  became duplicate results and inflated `count`.
- **My fix and side-effect check:** Removed the dead `outerjoin(song_tags)` from the query
  (and the now-unused `Tag` / `song_tags` imports), so the query selects `Song` rows
  filtered by title/artist only — each matching song appears exactly once. **Side-effect
  check:** ran `pytest tests/test_search.py` → 5/5 pass, including the multi-tag,
  single-tag, and no-tag no-duplicate cases and the "still returns matches" / "empty on no
  match" cases, so filtering behavior is intact. I confirmed tags are still present in the
  output (`q=heights` → one result with all 3 tags) and that the file's other function,
  `get_song`, was untouched. Full `pytest tests/` shows only the pre-existing Bug #5
  failures. See [services/search_service.py](services/search_service.py).
