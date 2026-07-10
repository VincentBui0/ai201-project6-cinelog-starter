# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->
I used AI to correct any wrongdoings I had while conducting this project. I would ask it hints on what needs to be resolved and what lines of code I should look at. In addition to this, I also used AI on how to resolve UUID conflicts as I have never seen such a thing before. All in all I used Claude Code to assist me better myself in applying AI as a software engineer.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist` to `add_to_watchlist` in `services/watchlist_service.py` and updated the import and call site in `routes/watchlist/watchlist.py`. Used Ctrl+Shift+F to search the whole project for `save_to_watchlist` and confirmed those were the only two occurrences.
**How I verified:** Ran `python -m pytest tests/ -v` — all 4 tests passed after the rename.

## Comment 2 — Deduplication
**What I did:** Added a duplicate check to `add_to_watchlist()` following the same pattern as `add_to_collection()` — query for an existing `WatchlistEntry` with the same `user_id` and `film_id`, and raise a custom exception if one is found. Defined `AlreadyInWatchlistError` in `watchlist_service.py` rather than reusing `AlreadyInCollectionError`, so each service owns its own exceptions.
**How I verified:** Ran `python -m pytest tests/ -v` — all 4 tests passed.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` modeled on `test_add_to_collection_nonexistent_film_raises` in `test_collection.py`. The test passes a fake UUID as `film_id` and asserts that `FilmNotFoundError` is raised. The `app` and `sample_user` fixtures weren't accessible from the new file because they were defined inside `test_collection.py` — pytest can only share fixtures across files via `conftest.py`. Moved the fixtures there and removed them from `test_collection.py`.
**How I verified:** Ran `python -m pytest tests/ -v` — all 5 tests passed.

## Comment 4 — Default visibility
**My position:**Private by default
**Reasoning:**A new user adding something to their watchlist is almost certainly not thinking about visibility at all — they're just saving a film. If that action silently makes it public, and they later discover friends (or strangers) can see it, that's a nasty surprise. The reverse isn't: finding out you can share your watchlist is a pleasant discovery, not a violation.
public=False is also the safer default from a trust standpoint. Users opt into exposure rather than having to remember to opt out.
The only case for public=True as default is if the product is explicitly social from the start — think Letterboxd, where sharing is the core loop. If your watchlist is primarily a personal "films I want to see" list, defaulting to public would be actively wrong.
**Tradeoff acknowledged:** public=False makes sharing harder to discover. Users who want a social watchlist have to go find the visibility setting; some won't bother. If the product has social features, defaulting to private quietly suppresses adoption of them.

## Comment 5 — Sort order
**My position:** Date-added wins for watchlists. The reviewer is right.
**Reasoning:**A watchlist is a queue, not an index. When someone adds a film, it's usually because something prompted it — a recommendation, a trailer, a conversation. That context fades fast. Surfacing recent additions keeps the list actionable; alphabetical order doesn't help you decide what to watch next.
Alphabetical makes sense for a collection (films you've already seen), where you're more likely to be scanning for a specific title. But a watchlist is different — you're not looking for something you know is there, you're picking what to watch. Recency is more useful signal than alphabetical position.
The one argument for alphabetical in watchlists is deduplication — it's easier to spot if you've already added something when titles are sorted. But that's solved by the duplicate check, not by the sort order.
Switch to date-added, descending.
**Engagement with reviewer's point:** Users want to see what they added recently — you agreed with it, so the engagement is just that: you found the argument convincing, and the queue framing is why. You could also note the one place you pushed back, which is that alphabetical has a legitimate use case in collections but not here.

## Comment 6 — Rebase
**What conflicted:**
Two conflicts came up during the rebase. First, a `.gitignore` conflict because both the feature branch and main had added one independently. Second, the UUID refactor on main had removed `WatchlistEntry` from `models.py` entirely — the model needed to be rewritten to use `db.String(36)` UUID foreign keys instead of integers, matching the pattern `CollectionEntry` uses after the refactor.

**How I resolved it:**
Resolved the `.gitignore` conflict by manually merging both versions and removing the conflict markers. Restored `WatchlistEntry` to `models.py` with UUID-compatible column types, added the missing relationships to `User` and `Film`, and updated `watchlist_service.py` to match. Because the duplicate commit history had become tangled during the rebase attempts, I created a clean branch (`feature/watchlist-clean`) from `origin/main` and committed each logical change separately from scratch.

**How I verified no conflict remains:**
Ran `python -m pytest tests/ -v` after the rebase — 5 passed. Confirmed with `git log --oneline` that the branch has no merge commits and sits cleanly on top of main.

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->
Watchlist Feature
Adds a watchlist so users can save films they want to watch, separate from their collection of films they've already seen.
What's included:

WatchlistEntry model with UUID foreign keys matching the post-refactor schema
add_to_watchlist(user_id, film_id) service function with film existence check and deduplication
GET /watchlist/<user_id> and POST /watchlist/<user_id>/add endpoints
Test for nonexistent film_id raising FilmNotFoundError

Design decisions:
Watchlists default to public=False. Users adding films to a personal "want to watch" list aren't thinking about visibility — defaulting to public would be a surprise. They can opt into sharing explicitly.
Sort order is date-added descending. A watchlist is a queue, not an index. Showing the most recently added films first keeps it actionable. Alphabetical makes sense for a collection where you're scanning for a title you know is there; it doesn't help you decide what to watch next.
Manual testing:
bash# Add a film to a watchlist
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_uuid>"}'

# View the watchlist
curl http://127.0.0.1:5000/watchlist/<user_id>

# Run the test suite
python -m pytest tests/ -v