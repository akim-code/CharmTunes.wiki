# PostgreSQL Database Schema

Users
| name:             | data type |
|-------------------|-----------|
| email             | string    |
| username          | string    |
| password_digest   | string    |
| session_token     | string    |
| date_of_birth     | string    |
| country_or_region | string    |
| plan              | string    |

Likes
| name:       | data type |
|-------------|-----------|
| playlist_id | integer   |
| song_id     | integer   |
| user_id     | integer   |

Songs
| name:  | data type |
|--------|-----------|
| album  | string    |
| title  | string    |
| artist | string    |
| length | string    |

Artists
| name:    | data type |
|----------|-----------|
| song_id  | integer   |
| album_id | integer   |

