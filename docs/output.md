[Back to the README](../README.md)

# Output

The tables and CSV columns are the same as in 2023, so the Kaggle datasets and code written for them keep working.

- `animeList` / `anime_list.csv`: 28 columns. `workId`, `url`, Japanese, English and other names, type,
  episodes, status, aired, premiered, producers, broadcast, licensors, studios, genres, themes, demographic,
  source, duration, rating, score, rank, popularity, members, favorites, number of scorers, `lastUpdate`.
- `reviews` / `reviews.csv`: 20 columns in the database. The CSV leaves out the reviewer's profile and
  avatar links, which leaves 18. `workId`, `reviewId`, `workName`, `url`, `postTime`, `episodesSeen`
  (only for reviews written before finishing, e.g. `(40/64 eps)`), `overallRating`, `author`, `review`,
  `recommendationStatus`, and the seven reaction counts `nice`, `loveIt`, `funny`, `confusing`,
  `informative`, `wellWritten`, `creative`.
- `crawlProgress`: new in 2026, used by `--resume`; not exported.

One title, as saved in `tmp/info/011979.json` (some of its 27 fields):

```json
{
    "workId": "11979",
    "url": "https://myanimelist.net/anime/11979/Mahou_Shoujo_Madoka%E2%98%86Magica_Movie_2__Eien_no_Monogatari",
    "jpName": "劇場版 魔法少女まどか☆マギカ 永遠の物語",
    "engName": "Puella Magi Madoka Magica the Movie Part 2: Eternal",
    "synonymsName": "Mahou Shoujo Madoka Magika Movie 2, Magical Girl Madoka Magica Movie 2",
    "workType": "Movie",
    "episodes": "1",
    "status": "Finished Airing",
    "aired": "Oct 13, 2012",
    "genres": "Drama, Suspense",
    "themes": "Mahou Shoujo, Psychological",
    "source": "Original",
    "duration": "1 hr. 51 min.",
    "rating": "PG-13 - Teens 13 or older",
    "score": "8.38"
}
```

## Compared with the v2 dataset (2023)

Some 2023 bugs changed the data, not only the code. New crawls differ in these ways:

- `recommendationStatus` now also holds `Not Recommended` and `Mixed Feelings`. Before, they were empty.
- `source` is filled when MAL shows it as a link, e.g. `Manga`. Before, it was empty.
- Review text no longer has a stray `...` in the middle of a sentence (MAL's "Read more" button) or the
  page's indentation.
- `reviews.csv` is sorted by date. Before, it was sorted alphabetically by the date text, so April came before January.
