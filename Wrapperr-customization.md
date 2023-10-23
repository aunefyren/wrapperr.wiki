Last revision: v3.1.4

# Custom string variables

These are variables to be used within text, which are later replaced when the page is loaded. This is done at `Wrapperr customization` within the admin panel.

Example: "Hey {user}!"

Result: "Hey Benny!"

## Works everywhere

These string variables work within every box

| String | Replacement|
|:-:|--:|
| {track_count} | The amount of tracks listened to by the user. |
| {movie_count} | The amount of movies seen by the user. |
| {show_count} | The amount of shows seen by the user. |
| {user} | The name of the user. |
| {user_id} | The Plex User ID of the user. |
| {wrapperr_version} | The current Wrapperr version. |
| {application_name} | The current Wrapperr application name. |
| {current_year} | The year when the page was generated. |
| {current_date} | The date when the page was generated. |

## Specific

These string variables only work within the box listed in the left.

### Movies
| Location | String | Replacement|
|:-:|:-:|--:|
| Movies subtitle | {movie_count} | |
| Movie completion title | {movie_finish_percent} | |
| Movies average completion title | {movie_finish_percent} | |
| Movie paused title | {movie_title} | |
| Movie paused subtitle | {pause_duration} | |
| One movie paused subtitle | {pause_duration} | |
| Movie oldest title | {movie_title} | |
| Movie spent title | {movie_sum_duration} | |

### Shows
| Location | String | Replacement|
|:-:|:-:|--:|
| Shows subtitle | {show_count} | |
| Shows title for top episode | {show_episode} | |
| Shows title for top episode | {show_title} | |
| Shows subtitle for top episode | {episode_play_sum} | |
| Shows subtitle for top episode | {episode_duration_sum} | |
| Shows title buddy section | {top_show_title} | |
| Shows title buddy section | {buddy_username} | |
| Shows subtitle buddy section | {buddy_duration_sum} | |
| Shows subtitle buddy section | {top_show_title} | |
| Shows title buddy section (none) | {top_show_title} | |
| Show spent title | {show_sum_duration} | |


### Music
| Location | String | Replacement|
|:-:|:-:|--:|
| Music subtitle | {track_count} | |
| Music subtitle | {track_count} | |
| Music subtitle | {track_count} | |
| Music subtitle | {track_count} | |
| Music subtitle | {track_count} | |
| Music subtitle | {track_count} | |