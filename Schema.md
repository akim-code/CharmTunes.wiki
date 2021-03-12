# PostgreSQL Database Schema

Users
| name:             | data type |
|-------------------|-----------|
| email             | string    |
| username          | string    |
| password_digest   | string    |
| session_token     | string    |
| date_of_birth     | dateTime  |
| country_or_region | string    |
| plan              | string    |

* email - unique and indexed
* plan - inclusion ["free", "premium"]
----
* User has many liked songs
* User has many liked playlists
* User has many playlists
----

Likes
| name:       | data type |
|-------------|-----------|
| playlist_id | integer   |
| song_id     | integer   |
| user_id     | integer   |

* User cannot like a song or playlist more than once
* likes belongs to a song
* likes belongs to a playlist
----

Songs
| name:  | data type |
|--------|-----------|
| album  | string    |
| title  | string    |
| artist | string    |
| length | string    |

----
Artists
| name:    | data type |
|----------|-----------|
| song_id  | integer   |
| album_id | integer   |

