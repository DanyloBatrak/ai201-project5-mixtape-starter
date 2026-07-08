# AI Usage

I used AI companion (Claude) throughout Milestone 3 primarily after identifying a suspicious function myself, by following the workflow recommended in the assignment.

Typical uses:

- After finding a function I suspected was buggy (e.g. rate_song(), update_listening_streak(), get_friends_listening_now()), I asked what edge cases could cause it to return the wrong value, then I verified any flagged edge case myself by writing a check script and running it against real data before trusting the diagnosis.
- I asked AI to explain the structural difference between add_to_playlist() and rate_song() after I had already noticed they should behave similarly but didn't.
- For Issue #5, I asked about the difference between datetime.weekday() and isoweekday() once I had already narrowed the bug down to a date/day comparison in the streak logic.
- AI helped me write and refine check_bug.py scripts to reproduce each bug with real data and confirm fixes afterward, and helped me phrase my RCA entries clearly once I had already worked out the technical content myself.
- I did not ask AI to find bugs before reading the relevant code myself; in each case I identified the suspicious function or line first, then used AI to help verify, test, or write up what I had already found.

## Where I had to verify or correct things myself

- When I first asked AI to adapt the Sunday-exclusion fix for streaks, my own edit changed `weekday() != 6` to `weekday() != 5`, which I mistakenly thought fixed the Sunday bug, however it moved the same bug to Saturday instead. My initial test only checked the Saturday->Sunday transition, so it passed and hid the new bug. It been like that until I ran a broader test across all seven day-of-week transitions that the Saturday case failed and I caught the mistake.
- I pasted Several times the wrong section into an RCA entry (e.g. Issue #1's "how I found it" initially had Issue #2's investigation pasted into it by mistake). AI caught these mismatches when I shared the draft, but I had to manually rewrite each one to reflect what I'd actually done for that specific bug. I know that AI could catch the inconsistency but couldn't know which investigation actually belonged where without me checking.
- For the notification KeyError, AI's first suggested assertion (`newest["notification_type"]`) was based on a guess about the dictionary's key names rather than the actual to_dict() implementation, and it failed. I had to run the code myself and print the raw dictionary to find the real key before the test could be fixed.
- I always ran the check scripts myself and confirmed that my printed output would matched what was claimed before writing the "side-effect check" field in each RCA entry. I didn't take AI's confirmation that a fix "should work" as sufficient without seeing real output first.

# Codebase Map

## Files and their roles

1. services/notification_service.py it creates and retrieves notifications. Notifications are generated when friends interact with a user's shared songs (adding to a playlist, rating a song). It exposes create_notification(), add_to_playlist(), rate_song(), get_notifications(), and mark_as_read().

2. services/playlist_service.py handles playlist logic.

File function:

- get_playlist_songs(), return the list of songs in a given playlist by examining the playlist_entries association table.

3. services/search_service.py it handles song search.

File function:

- search_songs() would filter Song records by title/artist and returns each match with its associated tags while get_song() retrieves a single song by ID.

4. services/feed_service.py handles the "Friends Listening Now" and general activity feed features.

File functions:

- get_friends_listening_now() would filter ListeningEvent rows by a recency threshold (RECENT_THRESHOLD) and deduplicates to one event per friend
- get_activity_feed() would return the most recent N events with no recency filtering.

5. services/streak_service.py handles listening streak logic.

Functions:

- record_listening_event() would log a ListeningEvent and calls update_listening_streak(), which increments, resets, or leaves a user's streak unchanged based on how many calendar days have passed since their last listen.

6. models.py defines the ORM models (User, Song, Playlist, Rating, Notification, ListeningEvent) and association tables (playlist_entries, song_tags) that the service layer queries against.

## Data flow: rating a song and notifying its sharer

1. A user submits a rating through whatever route/endpoint calls rate_song(user_id, song_id, score) in notification_service.py.
2. rate_song() validates the score (1–5), looks up the Song and the rating User, and checks for an existing Rating row for that user/song pair.
3. If a Rating already exists, its score is updated; if not a new Rating row is created and would be added to the session.
4. The change is committed to the database.
5. If the person rating the song is not the song's original sharer (song.shared_by != user_id), create_notification() is called to insert a new Notification row for the sharer, with notification_type "song_rated" and a message describing who rated the song and what score they gave.
6. The sharer can later retrieve this notification via get_notifications(sharer_id), which queries Notification rows for that user.

# Issue #1 The last song in a playlist never shows up

## Problem Description

In playlist_service.py I found the issue in the end of function get_playlist_songs. This line of code return only four but not five songs because inside of this line of code we had `[:-1]` which decrease number of appearing songs by 1. For example, if our code need to show 7 songs, then this line of code would show only 6.

## How I reproduced it

1. I picked an existing playlist from models with a known number of songs (e.g. playlist_id="a1d08fe9-7564-4b36-ac83-d1b30fbf3169", which has 7 songs per the playlist_entries table).
2. Called get_playlist_songs("a1d08fe9-7564-4b36-ac83-d1b30fbf3169").
3. Confirmed the returned list has only 6 songs, not 7 — the song at last position is missing from the output.
4. Repeated with a second playlist (e.g. playlist_id="c7c8c2ca-8768-4409-abf2-0a6ed69085b6") (7 songs) and got 6 back. It confirms that it's not specific to one playlist, it drops the last item every time due to the `songs[:-1]` slice.

## How I found the root cause

I opened services/playlist_service.py and read get_playlist_songs() from where it queries playlist_entries through to the return statement. Through the checking I find out that at the end of the function, the song list is returned as `songs[:-1]` instead of `songs`. This slice discards the last element of the list every time, regardless of how many songs the playlist actually has — the moment I saw the slice applied directly before the return, it was clear this was the cause rather than an issue with how the songs were queried or built.

## Root Cause

get_playlist_songs() builds the full list of songs correctly from playlist_entries; however, our return statement applies a `[:-1]` slice to that list before returning it. `[:-1]` always drops the final element of a list which means that every call to get_playlist_songs() would silently discard the last song in the playlist, despite of playlist length. For example, a 3-song playlist would return 2, a 7-song playlist would return 6, and so on.

## Solution

To make sure that our code show required number of songs I need to change this line of code into "return [song.to_dict() for song in songs]"

Then I re-ran get_playlist_songs() against both test playlists (7 songs each) after the fix. Both returned exactly 7 songs, including the previously-missing last entry.

# Issue #2 I got notified when a friend added my song to a playlist but not when they rated it

## Problem Description

In notification_service, rate_song() saves or updates the Rating row and returns, however it does not have create_notification() anywhere in the function that sent notification. This is inconsistent with add_to_playlist(), which calls create_notification() after every successful add to notify song.shared_by. As notification call was simply never written for the rating path, then we would not get notification that been created when a song is rated — despite the fact who rates, what song is been rated and what score they give.

## How I reproduced it

1. Selected a real user_id/song_id pair from the database.
2. Called rate_song(user_id, song_id, score) directly and checked get_notifications() for the song's sharer before and after.
3. Confirmed the notification count did not change after rating, while the same test against add_to_playlist() did produce a new notification.
4. Repeated with a second, used different user and song id's to rule out bad test data — same result both times.

## How I found the root cause

Firstly I opened services/notification_service.py and read both add_to_playlist() and rate_song() side by side, as these both fuction should to notify a song's sharer after a friend interaction. Then by comparing these two functions, I found that add_to_playlist() ends with a call to create_notification() guarded by `song.shared_by != added_by_user_id` while rate_song() has no equivalent call anywhere in its body.

## Root Cause

rate_song() never calls create_notification(), unlike add_to_playlist() in this module that represents a friend interaction with a shared song. The notification call for the rating path was simply never written, so the underlying Rating data saves correctly, but no notification is ever produced to alert the song's sharer that someone rated their song.

## Solution

To resolve this issue I need to add the create another block that sent notification when a song is rated inside rate_song fuction

I re-ran the reproduction test after the fix. A friend rating a song now produces exactly one new notification with notification_type "song_rated" and a correctly worded body. Rating your own song correctly produces no notification.

# Issue #3 The same song keeps showing up twice in search

## Problem Description

In services/search_service.py is supposed to return one dict per matching song, each including a `tags` list. Instead, songs with multiple tags appears twice in results once per tag instead of one.

## How I reproduced it

1. Identified songs with multiple tags by querying the song_tags table directly and grouping by song_id, title and artist.
2. Found "Crown Heights Anthem" by Borough Kings, which had 3 tags (rap, hip-hop, boom bap)
3. Called search_songs(Crown Heights Anthem) directly and see the results
4. Confirmed that search returned 3 duplicate entries for same song with same id, same artist and title instead of 1
5. Used song with one tag to cross check prev result and current result - song correctly returned exactly 1 entry while prev result give me multiple entries for the same songs. This confirms that problem came from tags count, not from query matching

## How I found the root cause

I opened search_songs() in search_service.py and read the query line by line. When I checked the section where joins Song to song_tags via `.outerjoin(song_tags, Song.id == song_tags.c.song_id)`, I noticed that the `.filter()` clause only checks Song.title and Song.artist — song_tags is never referenced in the filter or anywhere else in the function. This made me to suspect that join is our root cause because it wasn't doing any filtering work. then checked Song.to_dict() and confirmed it resolves `tags` independently via its own relationship, meaning the join in search_songs() wasn't needed to populate tags either.

## Root Cause

The root cause is query joined Song to song_tags with no corresponding filter or aggregation on the join. By joining one row of Song to multiple matching rows of song_tags produces one result row per tag, not one per song, and SQLAlchemy does not deduplicate Song objects across those rows by default. So a song with N tags produced N identical dicts in the returned list. As Song.to_dict() already resolves the `tags` field itself via a relationship, the join was never necessary in the first place — it existed but served no purpose in the function, while silently multiplying results.

## Solution

To deal with bug I removed unnecessary join `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` from search_songs to not duplicate same songs that has multiple tags

I re-ran the search against "Crown Heights Anthem" (3 tags) after the fix. Results returned exactly 1 entry, with `tags` correctly populated as `['rap', 'hip-hop', 'boom bap']` — confirming the fix removed the duplicate rows without losing tag data.

# Issue #4 Friends Listening Now shows people from yesterday

## Problem Description

services/feed_service supposed to sent the message about Friends Listening Now that shows people from today. Instead Friends Listening Now shows people from yesterday

## How I reproduced it

1. Identified user_id and its friend_id's
2. Called get_friends_listening_now() with chosen user_id, friend_id's and song_id
3. Confirmed that Friends Listing Now shows people from yesterday, not on this day.
4. Cross checked with different user_id, friend_id's and song_id - same outcome. It confirms that bug came from `RECENT_THRESHOLD = timedelta(hours=24)` not from query.

## How I found the root cause

I opened services/feed_service.py and read get_friends_listening_now() from top to bottom. Through this process I checked the function that filters ListeningEvent rows using `ListeningEvent.listened_at >= cutoff`, where `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD`. Checking the constant's definition at the top of the file showed `RECENT_THRESHOLD = timedelta(hours=24)`. The comparison logic itself was correct — the bug was in the value being compared against, not the query.

## Root Cause

In services/feed_service, RECENT_THRESHOLD was set to timedelta(hours=24). The function correctly returns friends whose most recent listening event falls within RECENT_THRESHOLD of now, but a 24-hour window is inconsistent with the feature's name and purpose ("Friends Listening Now"). By testing I confirmed this bug was not caused by a logic error in the query or deduplication step — it was a configuration value that didn't match the feature's intended behavior, which caused activity from up to a day ago to be presented as happening "now."

## Solution

To resolve the bug I need to switch `timedelta(hours=24)` into `timedelta(minutes=30)` to not show data about people from yesterday.

Then, I re-ran the test with two seeded events — one from 20 hours ago and one from 5 minutes ago. After the fix, the 20-hour-old event was correctly excluded, while the 5-minute-old event was still correctly included.

# Issue #5 My listening streak keeps resetting

## Problem Description

update_listening_streak() in streak_service.py is supposed to increment a user's streak by 1 whenever they listen on consecutive calendar days, per the function's own documented rules. However, the streak incorrectly resets to 1 on certain day-of-week transitions, even when the user listened on two consecutive days.

## How I reproduced it

1. I select a real user and set their listening_streak and last_listened_at to simulate having listened on a specific day.
2. Called update_listening_streak(user, now) with `now` set to exactly one day after last_listened_at.
3. Get result across all seven possible day-of-week transitions (Mon->Tue through Sun->Mon) and checked whether the streak incremented correctly each time.
4. Find out that the Saturday->Sunday transition failed to increment (reset to 1 instead of increasing), while all other transitions worked correctly. That means that some condition make incorrect result for Saturday->Sunday transition

## How I found the root cause

Firstly I opened services/streak_service.py and read update_listening_streak() line by line. The elif branch responsible for incrementing the streak included an extra condition beyond days_since_last == 1:`elif days_since_last == 1 and today.weekday() != 6:`. Since Python's weekday() returns 6 for Sunday, this condition is False whenever "today" is a Sunday, sending execution to the else branch and resetting the streak to 1 instead of incrementing it — even though the user listened on consecutive days.

## Root Cause

In one of update_listening_streak() conditions includes `today.weekday() != 6` as an additional requirement to another condition `days_since_last == 1`. This has no basis in the documented streak rules, which only care about how many days have passed since the last listen. As weekday() == 6 corresponds to Sunday, any user whose consecutive-day streak crossed into a Sunday had their streak incorrectly reset to 1 instead of incremented.

## Solution

To resolve this bug, I removed the `and today.weekday() != 6` condition entirely, so the elif branch increments the streak whenever exactly one day has passed, regardless of which day of the week it is.

Then I re-ran the day-of-week test across all seven possible transitions (Mon->Tue through Sun->Mon) after the fix. All seven now correctly increment the streak by 1, including the previously-broken Saturday->Sunday case.
