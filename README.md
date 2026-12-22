<div align="center">

![myanimelist-comment-crawler: anime info and user reviews into SQLite and Kaggle-ready CSV](docs/images/cover.png)

# myanimelist-comment-crawler

[![CI](https://github.com/NatLee/myanimelist-comment-crawler/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/myanimelist-comment-crawler/actions/workflows/ci.yml)
![Python 3.10–3.14](https://img.shields.io/badge/python-3.10%E2%80%933.14-blue)
[![License: MIT](https://img.shields.io/github/license/NatLee/myanimelist-comment-crawler)](LICENSE)
[![Kaggle dataset](https://img.shields.io/badge/Kaggle-MALCoD%20v2-20BEFF)](https://www.kaggle.com/datasets/natlee/myanimelist-comment-dataset-v2)

</div>

Collect anime information and user reviews from [MyAnimeList](https://myanimelist.net) (MAL) into a SQLite database, then export them as CSV. The files have the same columns as the MyAnimeList comment datasets on Kaggle, so code written for those keeps working.

It is for people who want review data for research: sentiment analysis, recommendation, or just finding out what everyone thought of an ending.

## What it does

| Feature | What you get |
|---|---|
| **Anime info** | 28 columns per title: Japanese, English and other names, studios, genres, scores, ranks |
| **Every review** | Text, rating, recommendation, episodes seen and the seven reaction counts |
| **SQLite and CSV** | One database while crawling, two Kaggle-ready CSV files when you export |
| **Resume** | Stop at any time and carry on with `--resume` |
| **Two sources** | The [Jikan-Edge](https://jikan.lucashdo.com) JSON API (default, works), or MAL's own pages |
| **Polite** | One request at a time, respects MAL's robots.txt, waits when a server asks it to |

**Does it still work?** Yes, through Jikan-Edge (checked 2026-11-04). Reading MAL's pages directly stops at the first request, because MAL's robots.txt now blocks it. [The details](docs/sources.md).

## Before you crawl

MyAnimeList's [terms of use](https://myanimelist.net/about/terms_of_use) (4E, updated 2026-10-16) limit automated
access to what a person could do with a browser and ask users not to aggregate site content for use elsewhere
or collect profile names. Review texts and usernames belong to the people who wrote them. Crawl slowly, keep
what you collect for research, and think twice before republishing usernames or full texts.

Jikan-Edge's public instance allows 60 requests a minute. The `jikan-edge` source uses 30 a minute and
waits whenever the API answers `429 Too Many Requests`. For a full crawl (tens of thousands of requests), run
[your own Jikan-Edge instance](https://github.com/LucasHenriqueDiniz/jikan-edge) and set its address in
`setting.ini`.

## Quick start

Python 3.10 or newer.

```bash
git clone https://github.com/NatLee/myanimelist-comment-crawler.git
cd myanimelist-comment-crawler
pip install -r requirements.txt

python info_spider.py --ids 5114,11979     # two titles into anime.db
python review_spider.py --ids 11979        # the reviews of one of them
python db_to_kaggle.py                     # anime_list.csv and reviews.csv
```

Leave out `--ids` to crawl everything. At the default pace that takes many hours; stop with Ctrl+C and continue with `python review_spider.py --resume`.

## Just want the data?

- [MALCoD](https://www.kaggle.com/datasets/natlee/myanimelist-comment-dataset), version 1: 130K reviews, 2006/11 to 2019/06.
- [MALCoDv2](https://www.kaggle.com/datasets/natlee/myanimelist-comment-dataset-v2), version 2: 220K reviews, 2006/11 to 2023/06.

## Documentation

| Document | What's in it |
|---|---|
| [Usage](docs/usage.md) | A real run with its output, all options, `setting.ini`, viewing the data with VisiData |
| [Output](docs/output.md) | Every table and column, an example record, what differs from the 2023 dataset |
| [Sources](docs/sources.md) | What works today and why, and how the two sources differ |
| [How it works](docs/how-it-works.md) | The three steps from ranking to CSV, and running the tests |

## Contributor

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## License

[MIT](LICENSE)
