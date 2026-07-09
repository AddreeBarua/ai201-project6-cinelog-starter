# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed save_to_watchlist() to add_to_watchlist() in services/watchlist_service.py to match the project's add_to_X naming convention (consistent with add_to_collection). Updated the import and the call site in routes/watchlist/watchlist.py.
**How I verified:** Ran a project-wide search (grep -rn "save_to_watchlist" --include="*.py" .) which returned zero results, confirming no call sites were missed. Ran the full test suite (pytest tests/ -v) — all 4 tests pass.

## Comment 2 — Deduplication
**What I did:** Added a duplicate check to add_to_watchlist() in services/watchlist_service.py. Before creating a new entry, the function now queries WatchlistEntry for an existing row with the same user_id and film_id. If a match is found, it raises AlreadyOnWatchlistError (a new exception class I added) instead of inserting a duplicate. I modeled this directly on the pattern in add_to_collection() in services/collection_service.py, which does the same query-first check and raises AlreadyInCollectionError. I also noticed that CollectionEntry has a UniqueConstraint on (user_id, film_id) in models.py while WatchlistEntry does not — which is why the service-level check matters here.
**How I verified:** Ran the full test suite (pytest tests/ -v) — all 4 tests pass.

## Comment 3 — Missing test
**What I did:** Created tests/test_watchlist.py with a new test, test_add_to_watchlist_nonexistent_film_raises. It verifies that calling add_to_watchlist() with a film_id that doesn't exist in the database raises FilmNotFoundError rather than a database integrity error. I modeled it on test_add_to_collection_nonexistent_film_raises in tests/test_collection.py, reusing the same app and sample_user fixture structure and the same pytest.raises assertion pattern.
**How I verified:** Ran pytest tests/test_watchlist.py -v — the new test passes. Ran the full suite (pytest tests/ -v) — all 5 tests pass.

## Comment 4 — Default visibility
**My position:** Keep public=True as the default.
**Reasoning:** CineLog is a community film-tracking app where users discover movies through each other — logging films, rating them, and building collections are all social activities. A public watchlist fits that purpose: sharing what you plan to watch invites recommendations and discussion, lets users compare interests, and helps people discover new films through others' watchlists. Defaulting to public maximizes the community value that CineLog is built around. This isn't inheriting a default blindly — it's aligning the default with what the platform is for.
**Tradeoff acknowledged:** The honest downside is that most users never change default settings, so some users who would have preferred privacy will end up with a public watchlist without realizing it — and a watchlist can reveal personal interests. Private-by-default would be the safer failure mode for those users. I still think public wins for CineLog specifically: joining a community film app is already opting into social features, and the public field exists on every WatchlistEntry, so any user who wants privacy can opt out without any schema change.

## Comment 5 — Sort order
**My position:** I agree with the maintainer — the default should be date-added (newest first). I implemented this change in get_watchlist().
**Reasoning:** A watchlist is a queue of what you plan to watch next. When I open a list like this (Netflix's "My List" or YouTube's "Watch Later"), I'm usually looking for something I recently saved because it's fresh in my mind and it's what I plan to watch next. Newest-first surfaces exactly that; alphabetical order only helps when you already know the title you're looking for, which is the rarer case.
**Engagement with reviewer's point:** The maintainer said "most users want to see what they added recently" — I agree, and there are two supporting pieces of evidence. First, my own usage pattern above matches that claim. Second, the codebase already agrees: get_collection() returns entries sorted by date_added descending, and test_get_collection_returns_newest_first explicitly enforces that behavior. Switching the watchlist to date-added therefore also makes the two list features consistent with each other, which alphabetical order would break.

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->