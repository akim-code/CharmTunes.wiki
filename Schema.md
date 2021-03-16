# PostgreSQL Database Schema

Users
| name:             | data type |
|-------------------|-----------|
| email             | string    |
| username          | string    |
| profile_name      | string    |
| password_digest   | string    |
| session_token     | string    |
| date_of_birth     | datetime  |
| country_or_region | string    |
| plan              | string    |

* email - unique and indexed
* username - unique and indexed
* profile - not null and indexed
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
| genre  | string    |

* a song belongs to an artist
* a song belongs to an album
* a song belongs to a playlist
* a song has many likes

----
Artists
| name:    | data type |
|----------|-----------|
| song_id  | integer   |
| album_id | integer   |

* Artists have many songs
* Artists have many albums

----
Albums
| name:    | data type |
|----------|-----------|
| song_id  | integer   |
| artist_id| integer   |
| artwork  | string    |

* Album has many songs
* Album belongs to an artist

----
Playlists
| name:  | data type |
|--------|-----------|
| song_id| string    |
| title  | string    |
| creator| string    |
| genre  | string    |

* creator is a foreign key to User's user_id
* Playlist belongs to a user
* Playlists have many songs
* Playlists have many likes

