# Codebase Map

## Main Files and Roles

- `app.py`: Creates the Flask application, configures the SQLite database, initializes SQLAlchemy, and registers the route blueprints for songs, playlists, users, and feed features.

- `models.py`: Defines the database models used by the app. This includes users, songs, playlists, playlist-song relationships, tags, notifications, listening activity, and related data objects.

- `seed_data.py`: Populates the database with sample users, songs, playlists, tags, listening activity, and notifications so the app can be tested locally.

- `routes/songs.py`: Handles song-related endpoints such as sharing songs, searching songs, and rating songs. These routes mainly parse request data and delegate the actual logic to service functions.

- `routes/playlists.py`: Handles playlist routes such as creating playlists, adding songs to playlists, and viewing playlist songs.

- `routes/users.py`: Handles user profile-related routes, including user streaks and notifications.

- `routes/feed.py`: Handles feed-related routes, including the activity feed and “Friends Listening Now.”

- `services/streak_service.py`: Contains the listening streak logic, including how streaks are updated and reset over time.

- `services/feed_service.py`: Contains the logic for generating feed results, including which friends appear in “Friends Listening Now.”

- `services/search_service.py`: Contains the song search logic and decides which matching songs are returned.

- `services/notification_service.py`: Creates and retrieves notifications for user actions such as adding songs to playlists or rating songs.

- `services/playlist_service.py`: Contains playlist retrieval logic, including how songs are ordered and returned from a playlist.

- `tests/`: Contains test files for streaks, search, and playlist behavior.

## Data Flow Example: User Rates a Song

One feature I traced is the song rating flow.

1. A user sends a request to rate a song through a route in `routes/songs.py`.
2. The route reads the `song_id`, user information, and rating value from the request.
3. The route delegates the business logic to `services/notification_service.py`.
4. The notification service updates or handles the rating-related behavior.
5. If the rated song belongs to or was shared by another user, the notification service is responsible for creating a notification.
6. The database stores the updated song/rating state and any notification record.
7. A user can later view notifications through routes connected to `routes/users.py`.

This shows the main pattern in the app: routes handle HTTP requests, but the important business logic is inside the `services/` layer.

## Architecture Notes

The app follows a route-service-model pattern.

- The `routes/` files receive requests and return responses.
- The `services/` files contain most of the application logic.
- The `models.py` file defines the database structure.
- The database is seeded through `seed_data.py`.
- Most bugs are expected to be in the `services/` layer because the README specifically says the routes call services and the open issues are tied to service files.

Before starting bug fixes, I noticed that each issue maps directly to a service file:
- Issue #1 maps to `streak_service.py`
- Issue #2 maps to `feed_service.py`
- Issue #3 maps to `search_service.py`
- Issue #4 maps to `notification_service.py`
- Issue #5 maps to `playlist_service.py`

## Navigation Notes

Before fixing any bugs, I explored the project architecture to understand how requests move through the application.

I first reviewed the database models in `models.py` to understand how users, songs, playlists, notifications, and listening activity are related.

Next, I traced one complete feature from a route into the service layer. I followed the song rating feature from `routes/songs.py` into `notification_service.py` to understand how routes delegate business logic to service functions.

This exploration gave me confidence that the bugs would most likely be found inside the service layer rather than the route handlers, matching the project documentation.

## Issue #3 — The same song keeps showing up twice in search

### How I reproduced it
I reproduced the issue by focusing on the song search feature and running the existing search tests with `pytest tests/test_search.py`. The reported issue involved duplicate songs appearing in search results, especially for songs connected to multiple related records.

### How I found the root cause
I started in `routes/songs.py` because the issue was about song search. The search route is `GET /songs/search`, and it calls `search_songs(query)` from `services/search_service.py`. In `search_service.py`, I found that the search query was using an `outerjoin` with the `song_tags` table even though the filter only searched `Song.title` and `Song.artist`. That made me confident the join was unnecessary and likely causing duplicate result rows.

### Root cause
The root cause was the unnecessary join to `song_tags` in `search_songs()`. If a song had multiple tags, the database join could produce multiple rows for the same song. Since the search function returned every row from the query, the same song could appear more than once. This bug only appeared under the condition that a matching song had multiple tag records.

### Fix and side-effect check
I removed the unnecessary `outerjoin(song_tags, Song.id == song_tags.c.song_id)` from the search query. The search feature only checks song title and artist, so removing the join keeps the intended search behavior while preventing duplicate rows.

As a side-effect check, I ran:

`pytest tests/test_search.py`

All 5 search tests passed, confirming that title and artist search still worked and duplicate search results were prevented.


## Issue #5 — The last song in a playlist never shows up

### How I reproduced it
I reproduced the issue by running the playlist tests with `pytest tests/test_playlists.py` and reviewing the playlist endpoint flow. The issue appeared when retrieving the songs for a playlist: the returned list was missing the final song even though the database query found the playlist's songs.

### How I found the root cause
I started in `routes/playlists.py` because the bug was about viewing songs in a playlist. The route `GET /playlists/<playlist_id>/songs` calls `get_playlist_songs(playlist_id)` from `services/playlist_service.py`. In that service function, I followed the query that retrieves songs ordered by playlist position. The query itself returned the songs, but the return statement used `songs[:-1]`, which made me confident the final item was being removed after the query.

### Root cause
The root cause was an incorrect list slice in `get_playlist_songs()`. The code used `songs[:-1]`, which means "return every song except the last one." Because of that, any playlist with multiple songs always dropped the final song before converting the results to dictionaries.

### Fix and side-effect check
I changed the return statement from:

`return [song.to_dict() for song in songs[:-1]]`

to:

`return [song.to_dict() for song in songs]`

This fixes the bug because the service now returns the full ordered playlist instead of excluding the last item. As a side-effect check, I ran:

`pytest tests/test_playlists.py`

The playlist tests passed, confirming that playlist retrieval still works and the final song is included.

I ran pytest tests/. Search and playlist tests passed, and the only failing test was an existing unrelated streak test for Issue #1. Since Bug #2 changed only feed_service.py and the failing test is in streak_service.py, this confirmed the feed fix did not break the tested playlist or search behavior.

## Issue #2 — Friends Listening Now shows people from yesterday

### How I reproduced it
I reproduced the issue by tracing the Friends Listening Now feature and reviewing the seeded listening events in `seed_data.py`. The seed data includes recent events from a few minutes ago and older events starting at 2 hours ago, with a comment saying older events should not appear in "listening now" after the fix.

### How I found the root cause
I started in `routes/feed.py` because the bug was about the feed. The route `GET /feed/<user_id>/listening-now` calls `get_friends_listening_now(user_id)` from `services/feed_service.py`. In that service, I found that `RECENT_THRESHOLD` was set to `timedelta(hours=24)`. I then checked `seed_data.py` and saw that older events were created with timestamps like `now - timedelta(hours=2 + i * 8)`, which meant some older events were still inside the 24-hour window.

### Root cause
The root cause was that `get_friends_listening_now()` defined "recent" as the last 24 hours. That window was too wide for a feature called "Listening Now." Because the cutoff was `datetime.now(timezone.utc) - timedelta(hours=24)`, users who listened several hours ago or yesterday could still appear in the feed. The intended behavior is to show only very recent listening activity.

### Fix and side-effect check
I changed `RECENT_THRESHOLD` from `timedelta(hours=24)` to `timedelta(minutes=30)`. This makes the feed show only friends who listened recently enough to reasonably count as "listening now."

As a side-effect check, I ran:

`pytest tests/`

The search and playlist tests passed. The only failing test was an existing unrelated streak test for Issue #1 in `streak_service.py`, which was not affected by my change to `feed_service.py`. This confirmed that my feed change did not break the tested search or playlist behavior.

## Issue #1 — My listening streak keeps resetting

### How I reproduced it
I reproduced the issue by running the streak tests with `pytest tests/test_streaks.py`. The failing test simulated a user listening on Saturday and then again on Sunday. The expected behavior was for the listening streak to increase from 1 to 2, but the streak reset instead.

### How I found the root cause
I started by reading `routes/users.py` to understand how listening streaks were accessed, then traced the logic into `services/streak_service.py`. Inside `update_listening_streak()`, I examined the conditions that determine whether a streak increments or resets. I found a conditional check that treated Sundays differently from every other day.

### Root cause
The root cause was the condition:

```python
elif days_since_last == 1 and today.weekday() != 6:

## Issue #4 — Rating a song does not notify the original sharer

### How I reproduced it
I reproduced the issue by tracing the song rating flow from `routes/songs.py`. The route `POST /songs/<song_id>/rate` calls `rate_song(user_id, song_id, int(score))` from `services/notification_service.py`. The reported behavior was that users received notifications when someone added their song to a playlist, but not when someone rated their song.

### How I found the root cause
I compared the working notification path in `add_to_playlist()` with the rating path in `rate_song()`. In `add_to_playlist()`, the service checks whether the actor is different from the original song sharer and then calls `create_notification()`. In `rate_song()`, the rating was saved and committed, but there was no equivalent notification creation step.

### Root cause
The root cause was that `rate_song()` updated or created a `Rating` record but never created a `Notification` for the song's original sharer. The notification system existed and worked for playlist additions, but the rating code path did not use the same notification pattern.

### Fix and side-effect check
I added notification creation inside `rate_song()` after the rating is created or updated. The fix checks `if song.shared_by != user_id` so users do not receive notifications for rating their own songs.

As a side-effect check, I ran:

`pytest tests/`

All 13 tests passed. I also checked that the existing playlist notification path was not changed, so adding rating notifications did not affect the working playlist notification behavior.