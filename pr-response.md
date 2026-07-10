# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:**: Rename save_to_watchlist to add_to_watchlist in both services/watchlist_service.py and routes/watchlist.py
**How I verified:** python -m pytest tests/ -v: All 4 test cases passed

## Comment 2 — Deduplication
**What I did:** Implement AlreadyInWatchlistError to add_to_watchlist from importing services/collection_service.py
**How I verified:** python -m pytest tests/ -v: All 4 test cases passed

## Comment 3 — Missing test
**What I did:** Write equivalent of add_to_watchlist onto tests/test_watchlist.py; Make conftest.py to import fixtures and delete fixtures from original source
**How I verified:**python -m pytest tests/ -v: All 5 test cases passed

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
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->