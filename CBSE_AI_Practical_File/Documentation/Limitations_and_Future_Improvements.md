# Limitations and Future Improvements — Amazon Music Clustering

All issues below were discovered directly from inspecting and executing the **unmodified** repository source code (`commit a441959`, branch `cbse_ai_practical_file`). None of these issues were silently patched before documentation.

---

## 1. Mixed-Format `release_date` Parsing Bug (`pandas 3.0.6`)

- **Location:** `src/data_preprocessing.py` → `add_decade()` (line 269): `pd.to_datetime(df['release_date'], errors='coerce')`
- **What the issue is:** The CSV contains mixed date string lengths: `21,494` rows as `YYYY` (22.4%), `71` rows as `YYYY-MM` (0.1%), and `74,272` rows as `YYYY-MM-DD` (77.5%). Without `format="mixed"`, `pandas 3.0.6` infers `%Y` from the first row (`"1922"`) and silently coerces all **74,343** non-`YYYY` rows (**77.6% of the dataset**) to `NaT`.
- **Why it matters:** Decade extraction silently discards over three-quarters of the catalogue, including **all 2020s tracks** (2,825 rows by raw year prefix) and most modern 1990s–2010s tracks.
- **Effect on results:** `18_decade_by_cluster.png` and the decade analysis narrative reflect only **21,494 year-only rows** (`1920s–2010s`), introducing strong historical sampling bias (vintage releases are disproportionately year-only). Clustering itself is unaffected because `decade` is excluded from the 10 clustering features.
- **Future improvement:** Pass `format="mixed"` to `pd.to_datetime()` or extract the 4-digit year with regex (`df['release_date'].str.slice(0, 4).astype(int)`) and filter/flag the `1900-01-01` anomaly (`Maldita sea la primera vez` by Los Pincheira del Sur).

---

## 2. Hardcoded Report Narratives & Static UI Text

- **Locations:**
  - `main.py` lines 449–458 (`k=3` vs `k=6` justification hardcodes `0.2431`, `0.1638`, `32.5%`, `1.5498`, `1.6974`, `137,015`), lines 514–519 (`76.7% Spoken Word`, `0.808`, `0.427`), lines 537–545 (decade narrative).
  - `app.py` lines 348–368 (DBSCAN & Hierarchical info boxes hardcode `0.287`, `0.956`, `3,428`, `0.245`, `1.567`, `~96%`).
  - `src/visualization.py` lines 728–731 (`plot_silhouette_diagram_precomputed()` hardcodes `"Cluster 0 shows weak silhouette"` — directly **contradicting** the actual plotted averages on that very chart: **Cluster 0 = `0.341` [strongest]**, Cluster 1 = `0.272`, **Cluster 2 = `0.156` [weakest]**!).
- **Why it matters:** If the dataset or hyperparameters change, the generated text report and dashboard messages would print stale numbers. Even today, the unrounded silhouette drop from `0.2431195` (`k=3`) to `0.1638495` (`k=6`) is **32.6%**, slightly different from the hardcoded **`32.5%`**.
- **Future improvement:** Format all summary sentences, percentages, and annotations dynamically from computed `metrics`, `cluster_profiles`, `crosstab`, and `sil_values` dictionaries.

---

## 3. PCA Scaling Inconsistency Between Pipeline and Dashboard

- **Locations:** `main.py` (line 148) + `src/visualization.py` (line 319) vs. `app.py` (`get_pca_data()`, lines 116–121).
- **What the issue is:** `main.py` computes PCA on `StandardScaler`-standardized features (zero mean, unit variance), whereas `app.py` computes PCA on `MinMaxScaler`-normalized values (`[0, 1]`) applied to the CSV's log-transformed and winsorized columns.
- **Why it matters:** Because `StandardScaler` and `MinMaxScaler` weight feature variances differently, the 2D PCA projections and explained-variance percentages shown live in Streamlit (`Clustering` page: **PC1 = `33.8%`, PC2 = `22.3%`, total `56.1%`**) do **not** match the saved static plot `07_pca_clusters_k-means.png` (**PC1 = `27.7%`, PC2 = `20.9%`, total `48.6%`**).
- **Future improvement:** Reuse `results.npz["scaled_X"]` (or fit `StandardScaler` consistently) inside `app.py::get_pca_data()` so live and saved PCA plots agree.

---

## 4. Duplicate Releases Appearing as Rank-1 Recommendations

- **Locations:** `data/raw/single_genre_artists.csv` (10,410 rows share a duplicate `name_song`) and `app.py` (`page_recommender()`, lines 684–697).
- **What the issue is:** The same song released as a single and later re-released on an album has two distinct `id_songs` values (e.g., *Astronaut In The Ocean* by Masked Wolf: `3Ofmpyhv5UAQ70mENzB277` [2021, pop 98] and `3VT8hOC5vuDXBsHrR53WFh` [2019, pop 76], identical audio features). Because `app.py` excludes only `sel_idx`, the duplicate release is returned as Rank 1 with `distance = 0.0000` and `similarity_score = 1.0000`.
- **Future improvement:** Filter out candidates sharing normalized `(name_song, name_artists)` with the query track (and deduplicate results) so users receive 10 genuinely distinct songs.

---

## 5. Severe Genre Imbalance & Keyword-Mapping Gaps

- **Locations:** `src/utils.py` (`GENRE_MAP`, lines 80–99) and `data/raw/single_genre_artists.csv`.
- **What the issue is:**
  - `GENRE_MAP` actually yields **18** genre families (not 15 as stated in `README.md`/comments).
  - **`Other`** absorbs **34,788 tracks (36.3%)** because regional genres (e.g., `chanson`, `kayokyoku`, `arabesk`, `bollywood`) and empty lists (`[]`, 1,876 rows) do not match any keyword.
  - **`Spoken Word`** (`10,144` tracks, 10.6%) is heavily dominated by German audio-drama franchises (`hoerspiel` / `kleine hoerspiel`, e.g., *Die drei ???*, *TKKG Retro-Archiv*).
  - Keyword matching is first-match-wins on raw stringified Python lists, so multi-genre rows (6,229 rows have 2–15 genres) may be misclassified by keyword order.
  - Despite the filename `single_genre_artists.csv`, 6,229 tracks have multiple genres and 1,876 have zero genres.
- **Future improvement:** Parse `genres` with `ast.literal_eval()`, expand regional/world genre rules, track multi-label tags, and evaluate balanced subsets.

---

## 6. Unused / Bypassed Modular Code & Dependency Drift

- **Locations:** `src/clustering.py`, `src/evaluation.py`, `src/visualization.py`, `requirements.txt`.
- **What the issue is:** `main.py` does not import `src/clustering.py` (which depends on `kneed.KneeLocator`, absent from `py -3.13`), nor several helpers in `src/evaluation.py` (`compute_silhouette`, `compute_davies_bouldin`, `compute_inertia`, `evaluate_all`) or non-precomputed functions in `src/visualization.py` (`plot_silhouette_diagram`, `plot_tsne_clusters`, `plot_dendrogram`).
- **Why it matters:** Code readers may assume `main.py` uses `KneeLocator` and `src/clustering.py`, when in fact `main.py` runs `MiniBatchKMeans`, `KMeans(algorithm="elkan")`, `DBSCAN`, and `AgglomerativeClustering` inline.
- **Future improvement:** Refactor `main.py` to delegate to updated `src/clustering.py` functions and remove dead code/unused dependencies (or pin exact tested versions in `requirements.txt`).

---

## 7. Configuration & Documentation Mismatches

| Item | Documented / `src/utils.py` | Actual `main.py` / Dataset |
|---|---|---|
| `DBSCAN min_samples` | `src/utils.py`: `10` | `main.py`: `5` |
| `Hierarchical n_clusters` | `src/utils.py`: `6` | `main.py`: `best_k` (`3`) |
| Genre family count | `README.md` / docstrings: `15` | Actual `GENRE_MAP` output: `18` |
| Metadata column names | `README.md` lines 220–222: `track_id`, `track_name`, `artist_name` | Actual CSV: `id_songs`, `name_song`, `name_artists` |
| GitHub clone URL | `README.md` line 172: `10UNknownboy` | `git remote -v`: `10Unknownboy` |
| Project name vs. dataset IDs | Named *Amazon Music Clustering* | 22-char Base62 Spotify track/artist IDs |
| Exported CSVs | `README.md` lists `clustered_songs.csv` / `v2` | `main.py` writes two identical copies for compatibility |
| Silhouette drop `k=3 → k=6` | `README.md` / `main.py`: `32.5%` | Unrounded ratio from `metrics.json`: `32.6%` (`32.605%`) |

---

## 8. Sampled Approximations for DBSCAN & Hierarchical Clustering

- **Locations:** `main.py` lines 212–248.
- **What the issue is:** Because full-dataset `DBSCAN` and Ward `AgglomerativeClustering` are memory/compute intensive (`O(n²)` distance/linkage matrices for 95,837 tracks), `main.py` fits `DBSCAN` on **15,000 tracks** (15.7%) and propagates labels via 1-NN `BallTree`, and fits `Hierarchical` on **8,000 tracks** (8.3%) and assigns remaining tracks to nearest sample centroids.
- **Why it matters:** Sampling alters density estimation for `DBSCAN` (core/border/noise boundaries depend on neighborhood density) and centroid assignment turns `AgglomerativeClustering` into a hybrid hierarchical-plus-nearest-centroid classifier on 91.7% of rows.
- **Future improvement:** Evaluate `HDBSCAN` / memory-efficient density clustering, tune `eps` via a *k*-distance plot, test multiple random seeds for stability, and validate `min_samples` scaled to dataset size.

---

## 9. Dataset Anomalies & Moderate Cluster Separation

- **Verified data anomalies:** `84` tracks have `tempo = 0.0` and `danceability = 0.0` (unestimated short/silent clips); `57` tracks have `loudness > 0 dB` (up to `+5.376 dB`); `duration_ms` spans `6.37 s` to `80.0 min` (DJ mixes); `1` row has placeholder date `1900-01-01`; `297` artist names collide across multiple `id_artists`.
- **Moderate silhouette (`0.2431`):** Musical audio features form a smooth continuum rather than isolated islands, so overlapping boundaries are expected — especially between Pop/Rock/Acoustic tracks.
- **No external evaluation of recommender:** The Song Recommender has no user feedback, click logs, or precision@K evaluation; it also restricts recommendations to the same K-Means cluster, which can miss close tracks just across a cluster boundary.
- **Minor UI/dashboard issues:** Streamlit `Overview` cluster-distribution bar chart uses continuous X-axis ticks (`-0.5, 0.0, 0.5, ...`) instead of discrete `{0, 1, 2}`; narrow viewports (`862×694`) clip metric cards/table columns; the `EDA` correlation heatmap forces white annotations onto pale near-zero cells and leaves dark colorbar ticks on a dark background; `duration_ms` displays log-transformed values under its original column name; `app.py` sidebar footer displays `Made by: Manglesh Kumar Singh` (repository author).
