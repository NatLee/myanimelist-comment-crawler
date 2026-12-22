[Back to the README](../README.md)

# Sources

## Does it still work? (checked 2026-11-04)

| How you run it | Status | Why |
|---|---|---|
| `--source jikan-edge` (the default since 2026-11-04) | **Works** | Anime info, the ranking and reviews all come through [Jikan-Edge](https://jikan.lucashdo.com), an open-source API over public MAL data. |
| `--source html` (the default until 2026-11-04) | **Stops at the first request** | MAL's [robots.txt](https://myanimelist.net/robots.txt) now lists `Scrapy` under `Disallow: /`. The crawler respects that and tells you to switch sources. The page parsers themselves still match MAL's pages of 2026-11-04 (see `tests/fixtures/html`). |
| The 2023 code, freshly installed | **Did nothing** | Scrapy 2.16 (May 2026) stopped calling `start_requests()`, so both spiders exited silently. Fixed here. |
| Jikan v4 (`api.jikan.moe`) | **Gone** | The public Jikan API [shut down on 2026-10-01](https://github.com/jikan-me/jikan-rest/issues/613); Jikan-Edge is one of the replacements its maintainer suggests. |

## Same columns, two sources

Both sources write numbers the way MAL's pages show them (`#2`, `3,752,360`, `9.10`). On 2026-11-04 the two
gave identical anime rows for the test titles except for the URL. The differences that remain:

| | `html` | `jikan-edge` |
|---|---|---|
| `reviews.url` | the reviews page the review was on (as in the 2023 data) | the review's own link, `reviews.php?id=...` |
| Review order | newest first | MAL's default order |
| Title URL / `workName` | as linked from the ranking | as the API returns it (one title spells ★ as ☆) |
| robots.txt | respected | not consulted; the API's rate limit is followed instead |
