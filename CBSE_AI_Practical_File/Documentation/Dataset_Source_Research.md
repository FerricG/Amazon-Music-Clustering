# Dataset Source Research — `single_genre_artists.csv`

## 1. Local Dataset Fingerprint (Verified Directly)

- **File path:** `data/raw/single_genre_artists.csv`
- **File size:** `19,114,847` bytes (~18.23 MiB / 19.11 MB)
- **Dimensions:** `95,837` rows × `23` columns
- **Missing values:** `0` across all 23 columns
- **Exact duplicate rows:** `0`
- **Duplicate `id_songs`:** `0` (`95,837` unique track IDs)
- **Unique `name_song`:** `85,427` (`10,410` duplicate-name rows, e.g., covers, remixes, episodes)
- **Unique `id_artists`:** `18,009` (all single-artist values; `0` multi-artist list strings)
- **Unique `name_artists`:** `17,662` (`297` artist names share multiple distinct `id_artists`, e.g., `Alex`, `Taxi`, `Venus`, `Tango`, `TNT` with 4 IDs each)
- **Unique `genres` strings:** `3,153` (list-formatted strings such as `['vintage chanson']`, `['hoerspiel']`, and empty `[]`)
  - Genre list lengths: `0` genres → `1,876` rows (2.0%); `1` genre → `87,732` rows (91.5%); `2–15` genres → `6,229` rows (6.5%)
- **Release date range:** `1900-01-01` to `2021-04-16` (`10,436` unique date strings)
  - Format counts: `YYYY` (`21,494`, 22.4%), `YYYY-MM` (`71`, 0.1%), `YYYY-MM-DD` (`74,272`, 77.5%)
- **Explicit flag:** `92,996` clean (`0`, 97.0%); `2,841` explicit (`1`, 3.0%)
- **Popularity (`popularity_songs`):** min `0`, max `98`, mean `26.0664`, std `16.2541`

### Sample Identifying Records

| `id_songs` | `name_song` | `name_artists` | `id_artists` | `release_date` | `duration_ms` | `danceability` | `energy` | `valence` | `tempo` | `genres` |
|---|---|---|---|---|---|---|---|---|---|---|
| `0IA0Hju8CAgYfV1hwhidBH` | La Java | Mistinguett | `4AxgXfD7ISvJSTObqm4aIE` | `1922` | `161427` | `0.563` | `0.184` | `0.654` | `133.088` | `['vintage chanson']` |
| `1b8HZQCqcqwbzlA1jRTp6E` | En Douce | Mistinguett | `4AxgXfD7ISvJSTObqm4aIE` | `1922` | `223440` | `0.427` | `0.180` | `0.431` | `78.459` | `['vintage chanson']` |
| `74CSJTE5QQp1e4bHzm3wti` | Maldita sea la primera vez | Los Pincheira del Sur | *(modern cumbia anomaly)* | `1900-01-01` | `233920` | — | — | — | — | `['cumbia ranchera']` |
| `3MXopdUtwhQPxDOdj39oDA` | Dior | Pop Smoke | — | `2021-04-16` | `216387` | — | — | — | — | `['brooklyn drill']` |

*(Top 5 most-represented artists are German audio-drama franchises: `Die drei ???` [3,856], `TKKG Retro-Archiv` [2,006], `Benjamin Blümchen` [1,503], `Bibi Blocksberg` [1,472], `Fünf Freunde` [812]. Top raw genres are `['hoerspiel']` [8,027], `['kleine hoerspiel']` [2,081], and `[]` [1,876].)*

---

## 2. Kaggle Search & Provenance Findings

### Direct Search for `single_genre_artists.csv`
- **Result:** **No verified standalone official Kaggle dataset** was found indexed under the exact filename `single_genre_artists.csv` or the exact 95,837-row dimensions.
- Multiple public **GitHub** repositories (e.g., `Deepak-Manian/Amazon-Music-Clustering`, `Shashwath-EP/AIML_Amazon-Music_Clustering`, and `10Unknownboy/Amazon-Music-Clustering`) bundle `single_genre_artists.csv` directly in the repository for coursework/portfolio projects titled *"Amazon Music Clustering"*. GitHub copies are redistribution clues, **not** verified original dataset sources.

### Match Against Underlying Kaggle Spotify Dataset
Searching by distinctive identifiers — specifically `id_songs = '0IA0Hju8CAgYfV1hwhidBH'`, `name_song = 'La Java'`, `name_artists = 'Mistinguett'`, `id_artists = '4AxgXfD7ISvJSTObqm4aIE'`, `release_date = '1922'`, `duration_ms = 161427`, `danceability = 0.563`, `energy = 0.184`, `valence = 0.654`, `tempo = 133.088` — directly matches rows in the **Spotify Dataset 1921–2020** family published on Kaggle by **Yamaç Eren Ay (`yamaerenay`)**:

- **Candidate Upstream Dataset Titles:** *Spotify Dataset 1921–2020, 600k+ Tracks* (and its companion *160k+ Tracks* version), containing relational tables including `tracks.csv` and `artists.csv`.
- **Kaggle Author / Uploader:** Yamaç Eren Ay (`yamaerenay`)
- **Upstream Dataset Page (search-verified family):** `https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks`
- **Upstream License (reported in Kaggle search results):** **Community Data License Agreement – Sharing – Version 1.0 (`CDLA-Sharing-1.0`)**. Users sharing or adapting data under CDLA-Sharing-1.0 should retain attribution and review the license text on the official Kaggle dataset page before public redistribution.
- **Structural Evidence of Derivation:**
  1. All track/artist identifiers (`0IA0Hju8CAgYfV1hwhidBH`, `4AxgXfD7ISvJSTObqm4aIE`) are 22-character Base62 **Spotify** IDs — **not** Amazon Music IDs — even though the project is titled *Amazon Music Clustering*.
  2. Column names carry `_songs` and `_artists` suffixes (`id_songs`, `popularity_songs`, `id_artists`, `name_artists`, `popularity_artists`), consistent with merging a tracks table with an artists table.
  3. Audio descriptors (`danceability`, `energy`, `key`, `loudness`, `mode`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `time_signature`, `duration_ms`) match Spotify Web API audio features.
  4. The latest `release_date` (`2021-04-16`) matches the April 2021 snapshot period of the `600k+ Tracks` Spotify dataset.

---

## 3. Verification Verdict & Attribution Status

| Aspect | Status | Explanation |
|---|---|---|
| Exact `single_genre_artists.csv` standalone Kaggle page | **Unverified** | No official Kaggle dataset page indexed under `single_genre_artists.csv` with 95,837 rows could be confirmed. |
| Exact creator/filtering script that produced `single_genre_artists.csv` | **Unverified** | The repo contains no ETL script showing how `single_genre_artists.csv` was constructed or filtered (and 6,229 rows still hold 2–15 genres; 1,876 rows hold `[]`). |
| Underlying Spotify track record provenance | **Strong Content Match (Upstream)** | Track ID `0IA0Hju8CAgYfV1hwhidBH` (*La Java*, Mistinguett, 1922) and exact audio-feature values match Yamaç Eren Ay's Kaggle Spotify Dataset (CDLA-Sharing-1.0). |
| Direct Amazon Music API origin | **Contradicted by data** | Track/artist IDs and feature schemas are Spotify-format metadata, not Amazon Music API outputs. |

*Note: No unverified Kaggle URL, uploader, or license has been attributed to `single_genre_artists.csv` directly. Both the unverified packaging status and the matching upstream Kaggle Spotify dataset are disclosed transparently.*
