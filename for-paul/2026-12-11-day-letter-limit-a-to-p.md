# Same-day letters stop at "p", and a "q" file is silently ignored

**What happened:** Susan's SISTERS pages all share the date 2026-10-14 and use the day-order letters: `2026-10-14` (the table of contents), then `a` (Prologue) through `p` (Chapter 15). I added a new page for a family chart as `posts/2026-10-14q sisters-family-chart.html`. The build said "nothing changed", with no warning: the file wasn't read at all (it didn't appear in `?verbose` either).

**Cause:** the filename pattern only allows `a` to `p`, for example `incs/PubSys.php:61`:

    preg_match("@posts/20\d\d-\d\d-\d\d[a-p]{0,1} .*$@", $fn)

The same `[a-p]` class is at lines 84, 441, 598, 920 and 960. A file with any other letter is treated like an undated draft and skipped without a word.

**Workaround:** I renamed it `2026-10-15 sisters-family-chart.html`. On this site the date is just a label, so that's fine.

**Suggestions (your call):**
- The guide (§3, "Filenames") says nothing about the limit. A sentence would do: "Letters run from a to p (17 posts a day at most); a file with any other letter is ignored."
- Or have the build warn about a file that starts with a valid date plus a letter outside a–p, since it was almost certainly meant to be a post. Widening the class to `[a-z]` would also work, if `get_timestamp_from_post_date` can space out more than 16 letters within one day.
