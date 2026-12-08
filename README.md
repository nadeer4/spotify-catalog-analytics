# Music Streaming Analytics: Cleaning a 114,000-Track Catalog to Guide Genre and Artist Decisions

An analytics case-study assignment. **Pulse**, a fictional music-streaming company, has a catalog of 114,000 Spotify track records across 114 genres and asks four questions:
1. Can the catalog table be trusted?
2. Which dataframe tool should the team use as the catalog grows?
3. Which artists are worth partnership talks?
4. Does explicit content perform differently?

**Author:** Romaisa Nadeem

**Tools:** Python · pandas · Polars · DuckDB (SQL) · matplotlib · MotherDuck (optional)

![Genre rank change](images/genre_rank_jump.png)

## Key findings

**1. One row is not one track.**

![Rows vs tracks](images/rows_vs_tracks.png)

The table has 114,000 rows but only 89,741 unique track IDs. A repeated ID turned out to be the *same recording listed once per genre label*: every column is identical except the genre. The data was also messy in smaller ways:
- 450 rows were exact duplicates.
- One record was broken (no artist or title, popularity and duration of 0).
- The same song also reappears under *new* IDs on compilations and re-releases.

**Fix:** a one-row-per-track table (89,740 rows) that combines each track's genre labels into a single field, so no information is lost.

**2. Duplication distorts genre rankings.**
10.4% of unique tracks have a popularity of exactly 0, and these zeros are concentrated in catalog-heavy genres: over half of all jazz, soul, country and rock records. Excluding them changes the ranking dramatically (chart above):
- **soul** rises from 101st to 16th,
- **house** rises from 61st to 5th,
- **electro** rises from 52nd to 4th.

58% of zero-popularity tracks are songs that exist in more than one version, which points to duplication, not a lack of listeners. Genres such as iranian and romance stay near the bottom either way, so their weakness is real.

**3. Five artists with broad, consistent strength.**
Ranking by average popularity alone rewards one-hit artists: half of all 29,858 artists have just one track. So the shortlist (built with SQL in DuckDB) requires at least 10 tracks, ranks by **median** popularity, and adds a **hit rate**: the share of an artist's tracks in the catalog's top quarter.

| Artist | Tracks | Median popularity | Hit rate | Weakest track | Audience |
|---|---|---|---|---|---|
| Travis Scott | 23 | 74 | 0.96 | 48 | Hip-hop |
| Stray Kids | 23 | 73 | 1.00 | 62 | K-pop |
| Frank Ocean | 21 | 73 | 1.00 | 64 | Soul / R&B |
| The Neighbourhood | 27 | 71 | 1.00 | 61 | Alt-rock |
| Farruko | 20 | 70.75 | 0.90 | 38 | Latin / reggaeton |

**4. Explicit content is not a popularity risk.**

![Explicit gap by genre](images/explicit_gap.png)

- **Overall:** explicit tracks (8.6% of the catalog) score about 4 points higher, and are more danceable and energetic.
- **Within genres:** the clear gaps are in **hardcore** (+24 points) and **emo** (+9), both favouring explicit tracks.
- **Hip-hop:** the apparent −59 gap is an artifact. 52% of explicit hip-hop records are zero-popularity compilation copies. Excluding them, the gap flips to +2.

**5. Pandas vs. Polars: pilot, don't switch.**
Polars ran several times faster on the genre summary (about 5.6× in the latest run), and both produce identical results. Still, both finish in milliseconds at this size. The recommendation is to keep Pandas for routine work, pilot Polars for heavy or scheduled jobs, and re-run the benchmark as the catalog grows.

**Recommendation:** Pulse should build a cleaned, one-row-per-song catalog view that links duplicate versions and flags zero-popularity copies, and use it for all genre and artist decisions. First uses:
- re-evaluate understated genres (soul, house, electro),
- validate the artist shortlist against Pulse's own streaming and cost data.

## Approach

| Part | Question | Methods |
|---|---|---|
| I | Can we trust the table? | Missing values, duplicate analysis, column-by-column comparison of repeated IDs, one-row-per-track aggregation |
| II | Pandas or Polars? | Identical genre summary in both libraries, result check (max difference = 0), repeated timing |
| III | Which artists? | DuckDB database, multi-artist split with SQL `UNNEST`, minimum-track rule, median and hit-rate ranking, genre coverage check |
| IV | Are low genre scores genuine? | Zero-share by genre, rank change with and without zeros, matching zero-popularity tracks to other versions of the same song |
| V | Explicit vs. non-explicit | Overall comparison, within-genre median gaps (genres with 30+ tracks in each group), robustness check excluding zeros |
| VI | Executive summary | Findings, limitations and recommendation for management |

## Limitations

- **Popularity is not streams or revenue.** It's a Spotify score that changes over time.
- **The sample is even by design.** The dataset has about 1,000 tracks per genre, so it reflects neither genre size nor artists' full catalogs.
- **Version matching is approximate.** Linking "the same song" by artist and title can miss remixes and live versions.
- **Associations only.** No finding shows cause and effect, and partnership costs aren't in the data.

## Repository structure

```
├── spotify_catalog_analytics.ipynb   # full analysis, with outputs
├── data/
│   └── dataset.csv                   # Spotify Tracks Dataset (114,000 rows)
├── images/                           # README charts
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/spotify-catalog-analytics.git
cd spotify-catalog-analytics
pip install -r requirements.txt
jupyter notebook spotify_catalog_analytics.ipynb   # run all cells (under a minute)
```

The notebook creates a local DuckDB file (`spotify.duckdb`). The optional MotherDuck step runs only if you set your own `MOTHERDUCK_TOKEN` environment variable.

## Data

[Spotify Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset) by Maharshi Pandya, BSD license. It contains 114,000 tracks with popularity scores, audio features and genre labels, and is included in `data/` with credit to its author.
