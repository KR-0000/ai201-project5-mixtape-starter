# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude Code throughout codebase orientation and debugging, with verification at every step rather than trusting explanations blindly:

- **File summaries during orientation**: I had the assistant read each file in `routes/` and `services/` and summarize what each function does, before I went hunting for bugs. This is what produced the codebase map below — it's based on actually reading every file, not guessing from names.
- **Tracing call chains**: For the rating flow and the playlist-add flow, I asked it to trace `route → service → notification` so I could compare the two notification call sites line-by-line for Issue #4. That side-by-side comparison is what made the missing call in `rate_song()` obvious.
- **Where I had to verify/override the AI**: For Issue #3 (search duplicates), my first pass — and the AI's first read of the code — assumed the `outerjoin` against `song_tags` would visibly multiply rows in the JSON response, matching the bug report. When I actually ran `search_songs("Crown Heights")` against the seeded multi-tag song, it returned exactly 1 result, not 3. I didn't accept that at face value (from the AI or my own first guess) — I dropped into a Python shell and checked the raw SQL row count directly (3 rows), then re-ran the identical query through SQLAlchemy's 2.0-style `select()/execute().scalars()` API instead of the legacy `session.query()` API the codebase uses, and got 3 rows back instead of 1. That confirmed the row multiplication is real at the SQL level, but SQLAlchemy's legacy `Query.all()` auto-deduplicates entities by primary key, which was silently masking it. This is documented in the Issue #3 entry below — the AI's first explanation ("the join causes visible duplicates") was incomplete, and I only trusted the real root cause after reproducing it myself two different ways.
- **Edge-case prompting**: For the streak logic, I asked "what's the difference between `datetime.weekday()` and `isoweekday()`" to confirm `weekday() == 6` really does mean Sunday before touching the comparison — Monday is `0`, Sunday is `6` in `weekday()`. I verified this against Python docs language, not just the AI's answer, since getting the day-of-week convention backwards would have produced a fix that looked plausible but reset the streak on the wrong day.

## Codebase Map

**`app.py`** — Flask application factory (`create_app`). Initializes a single `SQLAlchemy` instance (`db`), registers the four blueprints (`songs`, `playlists`, `users`, `feed`), and calls `db.create_all()` inside an app context. There is no `if __name__` production path that matters — the app must be started via `flask run` with `FLASK_APP=app:create_app`, since calling `python app.py` would re-import `app.py` under a different module name and create a second, conflicting `SQLAlchemy` registration with the *same* models module (the double-import error mentioned in the project brief).

**`models.py`** — All SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`). Two details that matter for the bugs:
- `friendships` is a self-referential many-to-many table populated symmetrically by `seed_data.py` (it inserts both `(u1, u2)` and `(u2, u1)` rows), so `user.friends` behaves like an undirected edge even though the underlying table is directed.
- `playlist_entries` carries an explicit `position` integer column — playlist order is NOT insertion order, it's whatever `position` says, which is why `get_playlist_songs` has to `ORDER BY position` explicitly rather than relying on relationship ordering.

**`routes/`** — Thin Flask blueprints. Every route parses the request, calls exactly one function in `services/`, and shapes the JSON response. No business logic lives in routes — e.g. `routes/songs.py:rate()` does input validation only and immediately delegates to `notification_service.rate_song()`.

**`services/`** — All business logic, one file per feature area:
- `streak_service.py` — `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`, which compares `today` to `user.last_listened_at.date()` and either leaves the streak alone (same day), increments it (exactly one day gap), or resets it to 1 (any other gap).
- `feed_service.py` — `get_friends_listening_now()` pulls all of a user's friends' `ListeningEvent`s newer than `RECENT_THRESHOLD`, then de-duplicates down to one (the most recent) event per friend. `get_activity_feed()` is the unfiltered version (most recent N events regardless of age).
- `search_service.py` — `search_songs()` does a single query: `Song` outer-joined to `song_tags`, filtered by `ILIKE` on title/artist.
- `notification_service.py` — `create_notification()` is the one shared helper that actually writes a `Notification` row. `add_to_playlist()` and `rate_song()` are both supposed to call it after their main side effect; `get_notifications()` / `mark_as_read()` handle retrieval.
- `playlist_service.py` — `create_playlist()`, `get_playlist()` (metadata only), `get_playlist_songs()` (joins `playlist_entries` to return songs in `position` order), `get_user_playlists()`.

**Pattern I noticed**: every route delegates immediately to a service function, and every service function takes plain IDs (strings) rather than model instances, doing its own `db.session.get(...)` and `raise ValueError(...)` for not-found cases, which routes catch and turn into 404s. This is consistent enough that when a route's behavior looks wrong, the service function with the same name is always where to look first — there's no logic hiding in the route layer.

**Data flow — a friend rates your song (and how it *should* notify you)**: `POST /songs/<song_id>/rate` (`routes/songs.py:rate`) parses `user_id`/`score` from the JSON body and calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score range, looks up the `Song` and the rating `User`, upserts a `Rating` row (one rating per `(user_id, song_id)` pair, enforced by a unique constraint), commits it, and returns the `Rating`. The matching flow for adding a song to a playlist (`add_to_playlist()`) does one extra step after its main side effect: it calls `create_notification(user_id=song.shared_by, ...)` so the original sharer gets pinged, *unless* they were the one who added it. `rate_song()` is structurally the same shape of function but was missing that last step entirely (see Issue #4 below) — there's no separate "rating model" with its own notification path, the notification was just supposed to be a second side effect at the end of `rate_song()`, mirroring `add_to_playlist()`.

---

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it**: Ran the existing `tests/test_streaks.py::test_streak_increments_on_sunday` test, which calls `update_listening_streak()` with a Saturday timestamp (streak → 1) followed by a Sunday timestamp one calendar day later. Before any fix, the assertion `streak == 2` failed with `streak == 1` — the streak was being reset instead of incremented, even though only one day had passed.

**How I found the root cause**: `routes/users.py:streak()` → `streak_service.get_streak()` confirmed the streak is just `user.listening_streak`, a stored int, so the bug had to be in whatever updates it: `update_listening_streak()`. Reading that function top to bottom, the branch that should fire for "exactly one day passed" is:
```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```
The moment I saw `today.weekday() != 6` tacked onto an otherwise-correct one-day-gap check, I was confident this was it — there's no reason a "did exactly one day pass" check should also care what day of the week it is. `datetime.weekday()` returns `6` for Sunday (Monday is `0`), so on any Sunday this condition is `False` even when `days_since_last == 1`, and execution falls through to the `else` branch.

**The root cause**: `today.weekday() != 6` is `False` every Sunday. So any time a user's most recent listen was yesterday *and* today happens to be a Sunday, the consecutive-day branch is skipped and the streak is reset to 1 by the `else` branch instead of incremented — even though the user listened on consecutive calendar days, which is exactly the condition the streak is supposed to reward.

**My fix and side-effect check**: Removed the `and today.weekday() != 6` clause entirely, leaving `elif days_since_last == 1:`. There is no legitimate reason for the increment condition to depend on weekday — the streak rule as documented in the function's own docstring is purely about calendar-day gaps. After the fix, all 5 tests in `test_streaks.py` pass, including the pre-existing same-day (`test_streak_does_not_double_count_same_day`) and skipped-day (`test_streak_resets_after_skipped_day`) tests, confirming the fix didn't loosen the reset behavior — it only removed the spurious Sunday exception. I also manually checked a Saturday→Sunday→Monday sequence in a Python shell to confirm the streak now increments twice in a row across that boundary instead of resetting mid-way.

---

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it**: Seeded the DB (`seed_data.py`) and called `GET /feed/<darius_id>/listening-now` via the Flask test client. Darius's friends are `nova` and `simone`. `simone` has a listening event from ~15 minutes ago (genuinely "now"), but `nova`'s only event inside the 24-hour window is from **2 hours ago** (seed data deliberately gives nova an "older" event at `now - 2h` and a "recent" event only to other users). Before any fix, the response included nova with `listened_at` 2 hours in the past, presented identically to simone's actually-recent entry — confirming a "currently listening" feed was surfacing someone who listened hours ago.

**How I found the root cause**: `routes/feed.py:listening_now` → `feed_service.get_friends_listening_now()`. The function's own docstring says it returns friends who listened "recently," filtered by `RECENT_THRESHOLD`. That constant is defined at module level: `RECENT_THRESHOLD = timedelta(hours=24)`. I checked the seed data's own comments, which explicitly describe events 2+ hours old as ones that "should NOT appear in listening now after fix," and events within 30 minutes as the ones that should. That told me the function's filtering logic (the `>= cutoff` query and the per-friend dedup loop) was working exactly as written — the only thing wrong was the threshold value itself being far too generous for a feature called "Listening *Now*."

**The root cause**: `RECENT_THRESHOLD` was set to 24 hours, which is a rolling window, not "today" and definitely not "right now." Any friend who listened at any point in the last 24 hours — including many hours ago, and depending on what time it currently is, sometimes technically the previous calendar day — gets treated as currently listening, because the query is simply `listened_at >= now - 24h`. The dedup-to-most-recent-event-per-friend logic is correct; it just operates over a candidate set that's an order of magnitude too wide.

**My fix and side-effect check**: Changed `RECENT_THRESHOLD` to `timedelta(minutes=30)`, matching the seed data's own definition of "recent" (events at 10/15/20 minutes ago) versus "old" (events starting at 2 hours ago). After the fix, calling the same endpoint for darius returns only `simone` — nova's 2-hour-old event correctly drops out. I checked `get_activity_feed()` (the *unfiltered* activity feed used elsewhere) to make sure I hadn't accidentally touched its behavior — it doesn't use `RECENT_THRESHOLD` at all, so it's unaffected, which is correct since that feed is explicitly meant to show older history, not just "now."

---

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it**: Searched for `"Crown Heights"`, which matches `seed_data.py`'s `"Crown Heights Anthem"` song that has 3 tags (`rap`, `hip-hop`, `boom bap`) — exactly the case the project brief calls out as the one that "exposes Issue #3." Calling `search_songs("Crown Heights")` directly, and also via `GET /songs/search?q=Crown Heights` through the Flask test client, both returned **1** result, not 3. The existing test (`tests/test_search.py::test_search_no_duplicates_multi_tag_song`) also passed without any code changes. I broadened the query to `q=a` (matches all 13 seeded songs, including all 5 multi-tag songs) and counted titles — still zero duplicates.

This is the one bug I could not reproduce as a visible symptom against the pinned `sqlalchemy>=2.0.0` dependency, so I dug into *why* before deciding whether to treat it as fixed already.

**How I found the root cause**: `search_service.py:search_songs()` does `db.session.query(Song).outerjoin(song_tags, Song.id == song_tags.c.song_id).filter(...).all()`. I ran the exact same join+filter as raw SQL in a Python shell (`select song.id from song join song_tags on ...`) and got **3 rows** for the 3-tag song — so the underlying SQL really does multiply rows once per tag, exactly as the bug report implies. But the ORM-level `.all()` call kept collapsing it to 1. To isolate *why*, I ran the identical statement two ways: through `db.session.query(Song)` (the legacy ORM `Query` API this codebase uses) and through SQLAlchemy 2.0's `select(Song)...; db.session.execute(stmt).scalars().all()` (the newer, non-legacy execution path). The legacy path returned 1; the 2.0-style path on the *same statement* returned 3. That was the moment I was confident I'd found the actual mechanism: SQLAlchemy's legacy `Query.all()` auto-deduplicates returned ORM entities by primary key for backwards compatibility, silently masking row multiplication from joins — but this is an ORM convenience behavior, not a property of the SQL being executed, and the 2.0-style API (which the project explicitly requires `sqlalchemy>=2.0.0` for) does not apply it.

**The root cause**: `search_songs()` joins `Song` to `song_tags` but never uses any column from `song_tags` in the `SELECT` or the `WHERE` filter — the join exists for no reason the function actually needs, since tags are loaded separately via `Song.tags` (a `lazy="subquery"` relationship) inside `to_dict()`. Because the join key (`song_tags.song_id`) is not unique per song, a song with N tags produces N joined rows at the SQL level. The bug is "conditional" exactly as the hint says: it's invisible today because the codebase happens to call the legacy `Session.query()` API, whose `.all()` quietly deduplicates by primary key — but that masking is incidental, not a guarantee, and the same query written with 2.0-style `select()`/`execute()` (or run by a future SQLAlchemy version that changes this legacy behavior) reproduces the reported duplicates immediately.

**My fix and side-effect check**: Added `.distinct()` to the query, which removes the row multiplication at the SQL level itself rather than relying on ORM-layer masking. I confirmed this by re-running the same 2.0-style `select(...).distinct()` / `execute().scalars().all()` check that had exposed 3 rows before — with `.distinct()` added it now correctly returns 1, proving the fix holds regardless of which query API touches this code in the future. I also re-ran the full `test_search.py` suite (5 tests, including the no-tag and single-tag cases) and confirmed nothing regressed for songs with 0 or 1 tags, since `.distinct()` is a no-op when there's nothing to deduplicate.

---

### Issue #4 — Notified for playlist adds but not for ratings

**How I reproduced it**: Picked a song shared by `nova`, had `darius` (a friend) rate it via `notification_service.rate_song(darius.id, song.id, 5)`, and checked `get_notifications(nova.id)` before and after. The notification count was identical (1 before, 1 after — that 1 pre-existing notification came from seed data's playlist-add example) — confirming ratings produce zero notifications for the song's sharer.

**How I found the root cause**: Per the brief's hint, I compared the working pattern (playlist add) to the broken one (rating) line-by-line. `routes/playlists.py:add_song` → `notification_service.add_to_playlist()`, and `routes/songs.py:rate` → `notification_service.rate_song()` — both are in the same file, both take a target user's ID and the relevant `Song`, and both should have a "thing happened, then notify" shape. Reading `add_to_playlist()` top to bottom, the last few lines are:
```python
if song.shared_by != added_by_user_id:
    create_notification(user_id=song.shared_by, notification_type="song_added_to_playlist", body=...)
```
Reading `rate_song()` top to bottom: it validates the score, upserts the `Rating`, calls `db.session.commit()`, and `return`s. There is no call to `create_notification` anywhere in the function — not a bug in *how* a notification is built, but the complete absence of the step. That's what made this "architectural, not a typo" as the brief warns: `rate_song()` simply never got the second half of the pattern that `add_to_playlist()` has.

**The root cause**: `create_notification()` is the single shared function responsible for writing `Notification` rows, and the established pattern in this codebase is "perform the main side effect, then call `create_notification()` for the song's `shared_by` user if they aren't the one who triggered it." `add_to_playlist()` follows that pattern; `rate_song()` was written without the second half of it. There's no flag, no exception being swallowed, no dead branch — the call to `create_notification()` for the `"song_rated"` case was never written at all.

**My fix and side-effect check**: Added the same shape of notification call to the end of `rate_song()`, after the existing `db.session.commit()`, guarded by `song.shared_by != user_id` (mirroring `add_to_playlist`'s `!= added_by_user_id` self-notify guard) so users don't get notified for rating their own songs. I verified both the positive case (friend rates your song → 1 new notification, type `"song_rated"`, body mentions the rater's username) and the negative case (you rate your own song → 0 new notifications) by re-running the repro script and by adding `tests/test_notifications.py` (see Regression Test below), which encodes both cases permanently. I also re-checked `add_to_playlist()` itself and `get_notifications()`/`mark_as_read()` to confirm I hadn't touched anything in the existing playlist-notification or read/unread flows — only `rate_song()` changed.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it**: Ran the existing `tests/test_playlists.py::test_playlist_returns_all_songs` test, which seeds a playlist with exactly 5 songs and asserts `get_playlist_songs()` returns all 5. Before any fix, it returned 4. I also manually queried a 7-song seeded playlist (`Late Night Vibes`) and confirmed the response only contained 6 songs, with the 7th (highest `position`) missing — regardless of how many songs were in the playlist, exactly one (the last by position) was always missing.

**How I found the root cause**: `routes/playlists.py:get_songs` → `playlist_service.get_playlist_songs()`. The function builds the query correctly — joins `playlist_entries`, filters by `playlist_id`, orders ascending by `position` — and the docstring even explicitly states "This function returns all songs in the playlist." That mismatch between the docstring's claim and the actual symptom told me to look at the very last line, not the query: `return [song.to_dict() for song in songs[:-1]]`. The `songs[:-1]` slice was the moment I was confident — it unconditionally drops the last element of an already-correctly-ordered list, for any playlist length, which exactly matches "the last song never shows up" regardless of how many songs are in the playlist.

**The root cause**: The function queries and orders the songs correctly, but then returns `songs[:-1]` instead of `songs`. Python's `[:-1]` slice always excludes the final element of the list. Since `songs` is already in correct playlist order at that point, this discards whichever song is in the highest `position` — the last song in the playlist — on every single call, independent of playlist length (including a 1-song playlist, which would return an empty list).

**My fix and side-effect check**: Changed `songs[:-1]` to `songs`. Re-ran `tests/test_playlists.py`: `test_playlist_returns_all_songs` (5 songs in → 5 out), `test_playlist_returns_songs_in_order` (exact ordered title list, including "Track 5" which the slice had been cutting), and `test_empty_playlist_returns_empty_list` (boundary check on the other side — an empty playlist must still return `[]`, not error on slicing). All three pass, confirming the fix works at both the empty-list boundary and the single-extra-song boundary without introducing an off-by-one in the other direction. I also checked `get_playlist()` (metadata only, doesn't touch `songs`) and `get_user_playlists()` to confirm neither one calls `get_playlist_songs()` internally, so this fix is isolated to the one endpoint that was actually broken.

---

## Regression Test

Added `tests/test_notifications.py`, covering Issue #4 (no prior test existed for the notification flow):
- `test_rating_a_friends_song_notifies_the_sharer` — asserts a `"song_rated"` notification is created for the song's sharer after a friend rates it.
- `test_rating_your_own_song_does_not_self_notify` — boundary check that rating your own song does not generate a self-notification.

I confirmed this test actually catches the original bug by temporarily restoring the pre-fix `notification_service.py` and re-running it: `test_rating_a_friends_song_notifies_the_sharer` failed (`assert 0 == 1`) against the buggy code and passes against the fixed code, with the full suite (15 tests) green afterward.

## Commit History

All five fixes (plus the regression test) are committed individually on `bugfix/mixtape`:
<img width="1468" height="384" alt="image" src="https://github.com/user-attachments/assets/05825838-1402-4c86-8da2-6382a9b01a69" />


```
1aaf985 test: add regression coverage for song-rating notifications
f1fd2b3 fix: deduplicate search results from the song_tags outer join
69700b0 fix: shrink Friends Listening Now window from 24h to 30m
8c9d7bd fix: notify song sharer when a friend rates their song
b444e59 fix: stop dropping the last song from playlist listings
9bf6b03 fix: increment listening streak across Sunday-to-Monday boundary
2dfdeaa Add .gitignore file and update README with setup instructions
7b64551 initial commit
```
