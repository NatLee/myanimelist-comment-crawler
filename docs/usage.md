[Back to the README](../README.md)

# Usage

## Install

Python 3.10 or newer.

```bash
git clone https://github.com/NatLee/myanimelist-comment-crawler.git
cd myanimelist-comment-crawler
pip install -r requirements.txt
```

## Quick start

These commands and outputs are from a real run on 2026-11-04.

```console
$ python info_spider.py --ids 5114,11979
00:08:01 INFO    info_spider: source jikan-edge (Jikan-Edge JSON API (community replacement for the retired public Jikan API)), database anime.db
00:08:03 INFO    [1] saved 5114 Fullmetal Alchemist: Brotherhood
00:08:05 INFO    [2] saved 11979 Puella Magi Madoka Magica the Movie Part 2: Eternal
00:08:05 INFO    info_spider finished (finished): 2 saved, 0 already saved, 0 failed

$ python review_spider.py --ids 11979
00:08:06 INFO    review_spider: source jikan-edge (Jikan-Edge JSON API (community replacement for the retired public Jikan API)), database anime.db
00:08:08 INFO    [1/1] 11979 Mahou_Shoujo_Madoka%E2%98%86Magica_Movie_2__Eien_no_Monogatari: page 1, 20 reviews
00:08:10 INFO    [1/1] 11979 Mahou_Shoujo_Madoka%E2%98%86Magica_Movie_2__Eien_no_Monogatari: page 2, 1 reviews (last page)
00:08:10 INFO    review_spider finished (finished): 21 reviews saved from 1 of 1 titles, 0 failed requests

$ python db_to_kaggle.py
00:08:12 INFO    wrote anime_list.csv
00:08:12 INFO    wrote reviews.csv
```

The original HTML source is still there with `--source html`. Today it stops at MAL's robots.txt and exits with status 1:

```console
$ python info_spider.py --source html --ids 11979
00:08:13 INFO    info_spider: source html (MyAnimeList web pages (original method; MAL's robots.txt currently blocks it)), database anime.db
00:08:14 ERROR   Stopping: Scrapy refused to send https://myanimelist.net/anime/11979 (Forbidden by robots.txt). The site's robots.txt does not allow this crawler there. Try another source, e.g. --source jikan-edge (see docs/sources.md).
00:08:14 INFO    info_spider finished (request_refused): 0 saved, 0 already saved, 0 failed
```

Leave out `--ids` to crawl everything: the whole ranking for `info_spider.py`, every saved title for
`review_spider.py`. At the default pace that is many hours; stop with Ctrl+C at any time and continue with
`python review_spider.py --resume`.

## Usage

```text
python info_spider.py   [--source {jikan-edge,html}] [--ids ID,ID] [--delay SECONDS] [--config FILE] [-v]
python review_spider.py [--source {jikan-edge,html}] [--ids ID,ID] [--resume] [--delay SECONDS] [--config FILE] [-v]
python db_to_kaggle.py  [--config FILE] [--out-dir DIR]
```

| Option | Default | What it does |
|---|---|---|
| `--source` | `jikan-edge` | Where to read from: the Jikan-Edge API, or MAL's web pages (`html`, the default until 2026-11-04). |
| `--ids` | everything | Only these MAL IDs, comma-separated (the number in `myanimelist.net/anime/5114/...`). |
| `--resume` | off | Reviews: skip titles finished earlier, restart unfinished ones at their last saved page. |
| `--delay` | per source | Seconds between requests. Defaults: html 7 (info) / 4 (reviews), jikan-edge 2. |
| `--config` | `setting.ini` | Settings file to use. |
| `-v`, `--verbose` | off | Also print Scrapy's own log. |

`--help` on each script prints the same. The 2023 commands still work and use the same default source,
with spider arguments in place of the options:

```bash
scrapy runspider info_spider.py --nolog -a ids=5114
scrapy runspider review_spider.py --nolog -a resume=1
scrapy runspider info_spider.py --nolog -a source=html    # the original page parser
```

When the crawl has to stop (robots.txt refuses it, there is nothing to crawl, five titles in a row fail),
the scripts say why and exit with status 1. A single title that fails is logged and skipped.

### Settings (`setting.ini`)

```ini
[SETTING]
RankIncrement = 50
[PATH]
TempWorkInfoFolder = tmp/info
[DATABASE]
DatabaseName = anime.db
[JIKAN_EDGE]
BaseUrl = https://jikan.lucashdo.com/v1
[MAL]
BaseUrl = https://myanimelist.net
```

`RankIncrement` is the number of titles per page of MAL's top anime list (html source). `TempWorkInfoFolder`
holds one JSON file per title. `[JIKAN_EDGE] BaseUrl` can point at your own instance. Settings files from
2023 (the first three sections only) still work; missing keys use these defaults.

## Tip: look at the data with VisiData

[VisiData](https://www.visidata.org/) shows SQLite databases and CSV files in the terminal
(`sudo apt install visidata`, then `vd anime.db`).

![VisiData showing a table](https://d33wubrfki0l68.cloudfront.net/a2039fda848c76b90ee0270854cd417a82bbd60e/0b350/img/woq9dm5llq-590.webp)
