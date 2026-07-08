# Mixtape Bug Hunt — Submission

**Author:** Kevin Balbuena Montes
**Branch:** bugfix/mixtape

---

## AI Usage

### AI Usage #1 — Codebase Orientation

I used ChatGPT to help me understand the Mixtape application architecture before touching any bug. Rather than jumping straight into the issue files, I asked it to explain how requests moved through the app — from routes into services — using the actual source code as context.

For example, I traced the search feature from `routes/songs.py` into `services/search_service.py` and asked ChatGPT to explain what each function was responsible for. This helped me understand that the route layer handles HTTP parsing and response formatting while the service layer owns the actual business logic. I used this pattern as my navigation strategy for every bug: always start at the route, follow the call into the service, read the logic there.

I verified the AI's explanation by reading the source code myself and confirming that each route function called the corresponding service function — the description matched exactly.

### AI Usage #2 — Debugging Assistance

I used ChatGPT while investigating two specific bugs: the playlist slice bug and the streak weekday bug.

For the playlist issue, I pasted the `get_playlist_songs()` function and asked ChatGPT to explain what `songs[:-1]` does. It correctly explained that the slice excludes the last element of a list. I confirmed this myself by reading the return statement in context and checking that no other function removed items from the list before it reached that point.

For the streak issue, I asked ChatGPT what Python's `datetime.weekday()` returns for Sunday. It told me Sunday returns `6`. I then went back to `streak_service.py`, found the condition `today.weekday() != 6`, and confirmed that this was exactly the condition preventing Saturday-to-Sunday streaks from incrementing. The AI pointed me to the right Python documentation, but I traced the condition myself to verify the diagnosis.

For the "Friends Listening Now" issue, I independently inspected seed_data.py and compared the timestamps against the filtering logic before deciding on the appropriate threshold.

---

## Codebase Map

### Main Files and Their Roles

**`app.py`**
Creates the Flask application, configures the SQLite database, initializes SQLAlchemy, and registers the route blueprints for songs, playlists, users, and feed. This is the entry point — nothing runs without it.

**`models.py`**
Defines the five core SQLAlchemy models: `User`, `Song`, `Playlist`, `PlaylistSong`, and `Notification`. Also defines `Tag`, `SongTag`, `ListeningActivity`, and `Rating`. The `PlaylistSong` table is a join table with an explicit `position` column — songs in a playlist have an ordered position, not just insertion order. This matters for Issue #5.

**`seed_data.py`**
Populates the database with sample users, songs, playlists, tags, listening activity, and notifications for local testing. The seed data also includes comments marking which listening events are "recent" vs. "older" — this is directly relevant to Issue #2.

**`routes/songs.py`**
Handles `GET /songs/search`, `POST /songs/<id>/share`, and `POST /songs/<id>/rate`. Each route parses the request and delegates to a service function. No business logic lives here.

**`routes/playlists.py`**
Handles `POST /playlists`, `POST /playlists/<id>/songs`, and `GET /playlists/<id>/songs`. The last route calls `get_playlist_songs()` from `playlist_service.py`.

**`routes/users.py`**
Handles user profile routes including `GET /users/<id>/streak` and `GET /users/<id>/notifications`.

**`routes/feed.py`**
Handles `GET /feed/<user_id>` and `GET /feed/<user_id>/listening-now`. The second route calls `get_friends_listening_now()` from `feed_service.py`.

**`services/streak_service.py`**
Contains `update_listening_streak()` — the function that increments or resets a user's listening streak based on when they last listened. This is where Issue #1 lives.

**`services/feed_service.py`**
Contains `get_friends_listening_now()` — filters listening activity by a recency threshold to show which friends are currently active. This is where Issue #2 lives.

**`services/search_service.py`**
Contains `search_songs()` — queries songs by title and artist. This is where Issue #3 lives.

**`services/notification_service.py`**
Contains `add_to_playlist()` and `rate_song()`. The first creates a notification when a song is added to a playlist. The second was missing the equivalent notification. This is where Issue #4 lives.

**`services/playlist_service.py`**
Contains `get_playlist_songs()` — retrieves songs from a playlist in order. This is where Issue #5 lives.

**`tests/`**
Contains `test_streaks.py`, `test_search.py`, and `test_playlists.py`. These are the test files used to verify fixes throughout the project.

### Data Flow — User Rates a Song

1. A user sends `POST /songs/<song_id>/rate` with a score in the request body.
2. `routes/songs.py` extracts `song_id`, `user_id`, and `score` from the request and calls `rate_song(user_id, song_id, score)` from `notification_service.py`.
3. `notification_service.py` looks up the `Song` record by `song_id`, checks whether a `Rating` already exists for this user and song, and creates or updates the record.
4. After saving the rating, the service checks whether `song.shared_by != user_id`. If true, it calls `create_notification()` to notify the original sharer.
5. The notification is stored as a `Notification` record in the database.
6. The original sharer can later retrieve their notifications via `GET /users/<id>/notifications` in `routes/users.py`.

This flow shows the central pattern: routes handle HTTP, services own business logic, and models represent database state.

### Architecture Pattern

Every route in this app delegates immediately to a service function. The routes do input parsing and response formatting. All business logic — streak calculations, feed filtering, search queries, notification creation — lives in the `services/` layer. This made navigation straightforward: whenever a bug report described a feature behavior, I started at the matching route and followed the first function call into the service.

---

## Root Cause Analysis

---

### Issue #1 — Listening Streak Resets on Sunday

**How I reproduced it**

I ran `pytest tests/test_streaks.py`. One test failed: it simulated a user listening on Saturday, then again on Sunday, and expected the streak to increment from 1 to 2. Instead, the streak reset to 1. The test failure message made the condition clear.

**How I found the root cause**

I started in `routes/users.py` to find where streaks were read, then followed the call to `update_listening_streak()` in `services/streak_service.py`. Inside that function, I read every conditional branch that could cause a streak to increment or reset. The branch for incrementing looked like this:

```python
elif days_since_last == 1 and today.weekday() != 6:
```

I recognized immediately that `today.weekday()` returns `6` for Sunday in Python, meaning this condition excluded Sunday from ever triggering a streak increment. If a user listened Saturday and returned Sunday, `days_since_last` would be `1` and `today.weekday()` would be `6` — so the condition evaluated to `False` and the streak reset instead of incrementing.

**Root cause**

The condition `today.weekday() != 6` excluded Sunday from the streak increment path. Python's `datetime.weekday()` returns `0` for Monday through `6` for Sunday. The intent was to prevent some edge case involving the start of a new week, but the check was wrong — it blocked legitimate consecutive-day listening whenever Sunday was the second day. Any user who listened on Saturday and came back on Sunday had their streak reset instead of extended.

**Fix and side-effect check**

I removed the `and today.weekday() != 6` condition from the increment branch, so the condition became:

```python
elif days_since_last == 1:
```

This means any consecutive day — including Sunday following Saturday — correctly increments the streak. I ran `pytest tests/test_streaks.py` and all streak tests passed. I also checked that the reset branch (which handles the case where `days_since_last > 1`) was unchanged, so streaks still reset correctly after a missed day.

---

### Issue #2 — Friends Listening Now Shows Stale Activity

**How I reproduced it**

I traced the "Friends Listening Now" feature by following `GET /feed/<user_id>/listening-now` in `routes/feed.py` to `get_friends_listening_now()` in `services/feed_service.py`. I also read `seed_data.py` and found listening events created with timestamps like `now - timedelta(hours=2 + i * 8)`, with a comment noting these older events should not appear in the feed after the fix. With a 24-hour threshold, those events were still inside the window.

**How I found the root cause**

In `feed_service.py`, I found this line near the top of `get_friends_listening_now()`:

```python
RECENT_THRESHOLD = timedelta(hours=24)
```

The threshold was then used to filter listening activity:

```python
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

Any listening event from the past 24 hours passed the filter, which meant users who listened many hours ago — or even the day before — appeared in a feed called "Listening Now." I compared this against the seed data timestamps and confirmed that the older events (2+ hours ago) were being included.

**Root cause**

`RECENT_THRESHOLD` was set to `timedelta(hours=24)`, which is far too wide for a feature meant to show who is listening right now. Because the cutoff was 24 hours in the past, users who listened earlier in the day or even yesterday still appeared in the "listening now" feed. The feature name and the threshold were not aligned.

**Fix and side-effect check**

I changed `RECENT_THRESHOLD` from `timedelta(hours=24)` to `timedelta(minutes=30)`:

```python
RECENT_THRESHOLD = timedelta(minutes=30)
```

This means only friends who listened in the last 30 minutes appear in the feed — a reasonable interpretation of "listening now." I ran `pytest tests/` and the search and playlist tests passed. The only failing test was the pre-existing streak test from Issue #1 (which I fixed separately), confirming this change did not affect other behavior.

---

### Issue #3 — Search Returns the Same Song Twice

**How I reproduced it**

I ran `pytest tests/test_search.py`. The tests exposed the duplicate result behavior — songs with multiple associated tags appeared more than once in search results. I also read the search function directly to understand the query structure before the fix.

**How I found the root cause**

I started at `GET /songs/search` in `routes/songs.py`, which calls `search_songs(query)` in `services/search_service.py`. Inside `search_songs()`, I read the SQLAlchemy query and found this:

```python
Song.query.outerjoin(song_tags, Song.id == song_tags.c.song_id) \
    .filter(or_(Song.title.ilike(...), Song.artist.ilike(...)))
```

The filter only checked `Song.title` and `Song.artist` — it had nothing to do with tags. But the query was still joining to the `song_tags` table. A SQL outer join on a one-to-many relationship (one song, many tags) produces one row per tag. If a song had three tags, the query returned three rows for that song. Since the results were returned directly without deduplication, the same song appeared multiple times.

**Root cause**

`search_songs()` performed an `outerjoin` with the `song_tags` table even though the search filter did not use any tag fields. When a song had multiple tag records, the join produced multiple rows for the same song. Because the function returned all rows without applying `.distinct()` or removing the join, matching songs with multiple tags appeared in the results once per tag.

**Fix and side-effect check**

I removed the `outerjoin(song_tags, Song.id == song_tags.c.song_id)` from the query entirely:

```python
Song.query.filter(or_(Song.title.ilike(...), Song.artist.ilike(...)))
```

Since tags are never used in the filter or the return value, the join served no purpose and removing it eliminates duplicate rows at the query level. I ran `pytest tests/test_search.py` and all 5 search tests passed. I also confirmed that the search function still matched songs by both title and artist, and that removing the join did not affect any other query or service function.

---

### Issue #4 — Rating a Song Does Not Notify the Original Sharer

**How I reproduced it**

I traced the rating flow starting from `POST /songs/<song_id>/rate` in `routes/songs.py`. The route calls `rate_song(user_id, song_id, score)` in `services/notification_service.py`. I read through that function and confirmed it saved the rating to the database but never called `create_notification()`. I then checked the existing notification behavior in `add_to_playlist()` in the same file, where notifications are correctly created.

**How I found the root cause**

I compared `add_to_playlist()` and `rate_song()` side by side in `notification_service.py`. In `add_to_playlist()`, after saving the database record, the code checks:

```python
if song.shared_by != user_id:
    create_notification(...)
```

In `rate_song()`, there was no equivalent block. The rating was saved and committed, but the function returned without ever checking `song.shared_by` or calling `create_notification()`. The infrastructure for notifications already existed and worked — it just was not used in the rating code path.

**Root cause**

`rate_song()` in `notification_service.py` created or updated a `Rating` record correctly but was missing the notification creation step. The working pattern from `add_to_playlist()` — check if the actor differs from the song's sharer, then create a notification — was never applied to the rating path. This meant rating a song produced no notification for the original sharer, even though the system was fully capable of sending one.

**Fix and side-effect check**

I added the notification creation block inside `rate_song()` after the rating is saved, following the same pattern as `add_to_playlist()`:

```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        message=f"Someone rated your song '{song.title}'",
        notification_type="rating"
    )
```

The guard `song.shared_by != user_id` ensures users do not receive notifications for rating their own songs. I ran `pytest tests/` and all 13 tests passed. I also confirmed the `add_to_playlist()` notification path was not touched and still worked as before.

---

### Issue #5 — Last Song in a Playlist Never Shows Up

**How I reproduced it**

I ran `pytest tests/test_playlists.py`. The failing test created a playlist with multiple songs and expected all of them to be returned by the `GET /playlists/<id>/songs` endpoint. The last song was always missing from the response. I then traced the endpoint to find where items were being dropped.

**How I found the root cause**

I started at `GET /playlists/<playlist_id>/songs` in `routes/playlists.py`, which calls `get_playlist_songs(playlist_id)` in `services/playlist_service.py`. I read the full function. The SQLAlchemy query correctly fetched and ordered all songs in the playlist. But the return statement was:

```python
return [song.to_dict() for song in songs[:-1]]
```

The `[:-1]` slice means "every element except the last one." No matter how many songs a playlist contained, the final song was always removed before the list was returned to the route.

**Root cause**

The return statement in `get_playlist_songs()` used the slice `songs[:-1]`, which in Python excludes the last element of a list. This meant that for any playlist with one or more songs, the last song in the ordered results was always dropped before the response was built. The database query was correct — it fetched all songs in the right order — but the slice silently discarded the final entry.

**Fix and side-effect check**

I changed the return statement from:

```python
return [song.to_dict() for song in songs[:-1]]
```

to:

```python
return [song.to_dict() for song in songs]
```

Removing `[:-1]` means the full ordered list is returned. I ran `pytest tests/test_playlists.py` and all playlist tests passed. I also checked that the query's `ORDER BY position` clause was unchanged, confirming that song order within the playlist was still preserved correctly after the fix.

---

## Git Log Screenshot

The screenshot below shows the commit history on my `bugfix/mixtape` branch. Each bug fix was committed separately using conventional `fix:` commit messages.

![Git Commit History](project5_git_commit_history.png)