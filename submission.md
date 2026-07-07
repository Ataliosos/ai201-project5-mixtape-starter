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