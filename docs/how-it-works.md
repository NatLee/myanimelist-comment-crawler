[Back to the README](../README.md)

# How it works

## How it works

```mermaid
flowchart LR
    subgraph src["Source (--source)"]
        direction TB
        html["html<br/>myanimelist.net pages"]
        edge["jikan-edge<br/>JSON API"]
    end
    src --> info["info_spider.py<br/>ranking + title pages"]
    info --> json[("tmp/info/*.json<br/>one file per title")]
    info --> anime[("anime.db<br/>animeList")]
    anime --> rev["review_spider.py<br/>one title at a time,<br/>page by page"]
    src --> rev
    rev --> reviews[("anime.db<br/>reviews + crawlProgress")]
    anime --> export["db_to_kaggle.py"]
    reviews --> export
    export --> csv["anime_list.csv<br/>reviews.csv"]
```

1. `info_spider.py` walks the all-time ranking (or only the IDs you give it) and saves every title to the
   `animeList` table and to `tmp/info/<id>.json`. Titles that already have a JSON file are skipped next time.
2. `review_spider.py` takes the titles from `animeList` and saves their reviews to `reviews`, page by page.
   It records each finished page in `crawlProgress`, so `--resume` can continue after a break.
3. `db_to_kaggle.py` writes `anime_list.csv` and `reviews.csv`, reviews sorted from oldest to newest.

## Development

```bash
pip install -r requirements-dev.txt
python -m pytest      # offline: a local fake site plays MAL and Jikan-Edge
ruff check .
```

The tests use small, anonymised copies of real pages and API answers from 2026-11-04 (`tests/fixtures`). CI
runs them on Python 3.10, 3.12 and 3.14, plus once with the oldest versions `requirements.txt` allows.
