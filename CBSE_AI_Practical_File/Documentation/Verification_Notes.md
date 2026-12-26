# Verification Notes — Amazon Music Clustering Practical File

- **Verification Date:** 2026-12-26
- **Repository:** `https://github.com/10Unknownboy/Amazon-Music-Clustering.git`
- **Local Worktree:** `C:\Users\mangl\.gemini\antigravity\worktrees\Amazon-Music-Clustering\cbse_ai_practical_file`
- **Branch / HEAD Commit:** `cbse_ai_practical_file` / `a441959` (22 commits, Apr 12 – May 19, 2026)
- **Original Repository Integrity:** No tracked source files or raw CSV records were modified.

---

## 1. Execution Verification

| Command | Runtime | Exit Status | Key Verified Outputs |
|---|---|---|---|
| `py -3.13 datainsights.py` | ~15 s | `0` (Success) | `outputs/data_insights_output.txt` (95,837 rows × 23 cols, 0 NaNs, 0 exact duplicates, 10,410 duplicate titles, 17,662 unique artists, 3,153 unique genres) |
| `py -3.13 main.py` | `123.0 s` (2.1 min) | `0` (Success) | `data/processed/clustered_songs_v2.csv`, `clustered_songs.csv`, `results.npz`, `metrics.json`, `outputs/cluster_summary_report.txt`, 20 PNGs in `outputs/plots/` |
| `py -3.13 -m streamlit run app.py --server.headless true --server.port 8501` | Daemon | Verified live | Opened via browser subagent at `http://localhost:8501`; zero Streamlit exceptions or runtime errors |

### Runtime Environment
- Default `python` on PATH: `Python 3.15.2` (project packages missing).
- Execution interpreter used: `py -3.13` (`pandas 3.0.6`, `numpy 2.5.4`, `scikit-learn 1.9.1`, `matplotlib 3.11.2`, `seaborn 0.13.2`, `scipy 1.18.1`, `streamlit 1.66.0`, `joblib`, `reportlab 5.0.1`, `Pillow 12.3.0`, `PyMuPDF 1.28.2`).
- Missing optional packages in `py -3.13`: `kneed` (only imported by unused `src/clustering.py`), `python-docx` (DOCX was built via pure Python stdlib OOXML instead — ZIP and XML integrity verified).

---

## 2. Reproduced vs. Repository-Documented Metrics

| Metric | Documented (`README.md` / `app.py`) | Reproduced (`metrics.json`) | Match Status |
|---|---|---|---|
| K-Means (k=3) Silhouette | `0.2431` | `0.2431195...` | Exact match (4 decimals) |
| K-Means (k=3) DBI | `1.5498` | `1.549825...` | Exact match (4 decimals) |
| K-Means (k=3) Inertia | *(not in README)* | `632,581.27` | Reproduced (`632,581.3`) |
| K-Means (k=3) Sizes | `12,787 / 52,177 / 30,873` | `12,787 / 52,177 / 30,873` | Exact match |
| K-Means (k=6) Silhouette | `0.1638` (in `main.py` text) | `0.1638495...` | Exact match (4 decimals) |
| K-Means (k=6) DBI | `1.6974` (in `main.py` text) | `1.6974277...` | Exact match (4 decimals) |
| K-Means (k=6) Inertia delta | `137,015` (in `main.py` text) | `137,015.06` | Exact match |
| Silhouette drop `k=3 → k=6` | `32.5%` (hardcoded) | `32.605%` (`32.6%`) | Minor rounding difference |
| DBSCAN Silhouette | `0.2866` | `0.286645...` | Exact match (4 decimals) |
| DBSCAN DBI | `0.9564` | `0.956401...` | Exact match (4 decimals) |
| DBSCAN Clusters / Noise | `2` clusters / `3,428` noise | `2` (`92,312 / 97`) / `3,428` noise | Exact match |
| Hierarchical Silhouette | `0.2454` | `0.245431...` | Exact match (4 decimals) |
| Hierarchical DBI | `1.5666` | `1.566601...` | Exact match (4 decimals) |
| Hierarchical Sizes | `3` clusters | `3` (`30,122 / 12,593 / 53,122`, permuted IDs) | Exact match; ARI vs K-Means = `0.8889` |
| Cluster 0 Spoken Word % | `76.7%` | `76.7%` | Exact match |
| Static `06_silhouette_diagram.png` title | Hardcoded: "Cluster 0 shows weak silhouette" | Actual avgs: `C0=0.341`, `C1=0.272`, `C2=0.156` | **Contradiction caught!** |
| PCA variance explained | `main.py` (`StandardScaler`): `48.6%` (`27.7% + 20.9%`) | Live `app.py` (`MinMaxScaler`): `56.1%` (`33.8% + 22.3%`) | **Scaling divergence confirmed!** |
| `add_decade()` parsed dates | All rows implied | `21,494` parsed, `74,343` `NaT` (77.6% dropped) | **pandas 3.x mixed-date bug confirmed!** |
| `t-SNE` stratified sample | Target `10,000` | Actual `9,999` | Minor int-truncation mismatch |

---

## 3. What Could NOT Be Verified / External Gaps

1. **Exact standalone Kaggle dataset upload for `single_genre_artists.csv`:** No official Kaggle page matching the exact filename and 95,837-row count could be verified (upstream track records match Yamaç Eren Ay's Kaggle Spotify Dataset, `CDLA-Sharing-1.0`).
2. **Individual team-member contributions:** Git history lists only `10Unknownboy`; `app.py` footer lists `Manglesh Kumar Singh`. No evidence links Harshit Kumar, Divyom Vaish, Devesh Mishra, or Karthik Verma to specific source modules.
3. **Standalone CBSE practicals & Orange Data Mining labs:** No `.ows` workflows, standalone Linear Regression scripts, Computer Vision labs, or Generative AI activities exist in this repository.
4. **UN SDG alignment & 3-minute Capstone Video Pitch:** Not present in this repository.
5. **Microsoft Word rendering of DOCX:** `soffice`/`libreoffice`/`pandoc` are not installed on this machine. The `.docx` package was validated structurally (`zipfile.testzip()` + XML parsing of every `.xml`/`.rels` part, 0 broken internal relationships, 34 embedded images). Users should open it once in Microsoft Word / Google Docs and press `Ctrl+A` then `F9` if updating pagination fields.

---

## 4. Final Deliverable QA Summary

- **PDF (`CBSE_Class_XII_AI_Practical_File.pdf`):** `8,548,664` bytes | **43 pages** | **34 figures** | **51 PDF outline bookmarks** | **118 links** (102 internal TOC links + 16 clickable external Reference URLs) | **0 blank pages** | **0 HTML entity leaks** | All 43 pages rendered via PyMuPDF and visually inspected via 8 contact sheets.
- **DOCX (`CBSE_Class_XII_AI_Practical_File.docx`):** `7,133,590` bytes | **34 embedded PNG figures** | ZIP & XML integrity passed | **0 broken internal relationships** | **0 double-escaped entities**.
- **Streamlit Live Verification (6/6 Pages at `1440×1050`):** `Overview` (`95,837` tracks, `3` clusters, `17,662` artists, `18` genre families), `EDA` (Feature Statistics + Correlation Heatmap), `Clustering` (live MinMaxScaler PCA `33.8% + 22.3% = 56.1%`), `Profiles` (Normalized Heatmap), `Explore` (Cluster `0` + `Spoken Word` = `9,811 of 95,837` tracks + Download CSV button), and `Recommender` (`Astronaut In The Ocean`, Rank 1 duplicate = `1.0000`).
- **Original Repository:** `git diff --stat` empty (no tracked files or raw CSV records modified).
