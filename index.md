# Predicting Spotify Track Popularity from Audio Features 
*Exploratory Data Analysis, Hypothesis Testing, and Regression Modeling*

---

## Introduction

### Overview & Research Question
Every day, tens of thousands of new songs are uploaded to Spotify. Before a song gets any streams, Spotify already knows its basic release details and audio traits (like tempo, loudness, and danceability). The central question that this project focuses on is: **Do tracks that are more danceable tend to be more popular, and how well do audio and metadata features predict a track's popularity?**

### Why This Matters
Understanding what makes a song perform well is useful for both music creators and listeners. For artists, seeing which sound traits (like energy or danceability) and release details (like genre or release year) connect to higher popularity helps them understand how new songs perform without relying on how famous the artist already is. For listeners, comparing different styles of music shows how Spotify's popularity score changes across different kinds of fans and listening habits.

### Dataset & Relevant Columns
To answer this question, I combined two Spotify datasets (music_tracks.csv and artists.csv) by matching each song's main artist to their artist profile. I focused on five distinct genres: classical, hip-hop, death-metal, country, and electronic. This resulted in a cleaned dataset of 4,922 songs (rows) and 29 columns. Listed below are the columns I used in my analysis and prediction models:

| Column | Description |
| :--- | :--- |
| `track_id` | Spotify's unique identifier for the track |
| `track_name` | Name of the track |
| `artists` | Name(s) of the artist(s), separated by semicolons |
| `popularity` | Spotify popularity score from 0–100, based on total plays and recency (higher = more popular) |
| `danceability` | How suitable the track is for dancing, based on tempo, rhythm stability, and beat strength (0–1) |
| `energy` | Perceptual intensity and activity: fast, loud, noisy tracks score high; classical scores low (0–1) |
| `duration_ms` | Duration of the track in milliseconds |
| `release_date` | Release date of the track (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY`) |
| `explicit` | Whether the track contains explicit content |
| `loudness` | Overall loudness of the track in decibels (dB), typically ranging from -60 to 0 dB |
| `valence` | Musical positiveness: high values sound happy and cheerful; low values sound sad or angry (0–1) |
| `tempo` | Estimated beats per minute (BPM) |
| `acousticness` | Confidence that the track is acoustic rather than electronically produced (0–1) |
| `time_signature` | Estimated number of beats per measure (typically 3 or 4) |
| `track_genre` | Genre of the track, as labeled by Spotify |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning Steps & Data Generating Process
To prepare the dataset for reliable analysis and modeling, I performed the following cleaning steps:

* **Selecting Five Distinct Genres (`classical`, `hip-hop`, `death-metal`, `country`, `electronic`):** Rather than comparing overlapping subgenres (like `edm` vs. `house`), I kept five very different music styles which highlights clear acoustic differences across genres.
* **Removing Duplicate Tracks & Missing Values:** Since Spotify's catalog often indexes the same recording across multiple albums, I deduplicated rows by `track_id` and dropped tracks missing a `track_name` or `popularity` score so each song is only counted once.
* **Replacing Sentinel Values with `NaN`:** Spotify's audio analyzer outputs `-1` for `key` and `0` for `tempo` when it can't detect a clear musical pitch or steady beat. Leaving `0` as a real tempo would falsely skew average BPM downward, so I converted `tempo` entries to `NaN`.
* **Standardizing Dates & Durations:** Because older catalog releases sometimes only record a release year (`YYYY`) while newer tracks record an exact day (`YYYY-MM-DD`), I parsed mixed `release_date` strings into uniform dates and extracted `release_year`. I also converted `duration_ms` into `duration_min` so it would be easier to read.
* **Merging `music_tracks.csv` with `artists.csv`:** Tracks with featured artists list multiple names separated by semicolons. To prevent duplicating track rows during the merge, I extracted each track's **primary (first-listed) artist** (`primary_artist`), deduplicated `artists.csv` by keeping the artist profile with the highest `followers` count, and performed a **left join**. Keeping all `4,922` tracks—even the `83` tracks whose primary artist was absent from `artists.csv` avoids selection bias against lesser-known artists and allowed me to be able to test missingness patterns in Step 3.

#### Preview of Cleaned DataFrame 

| | `track_id` | `track_name` | `primary_artist` | `track_genre` | `popularity` | `danceability` | `energy` | `duration_min` | `explicit` | `release_year` | `followers` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | `7wrYBASu0OoxoDErd4Edxd` | Zara Zara | Bombay Jayashri | classical | 58 | 0.643 | 0.268 | 4.971100 | False | 2001 | 124188.0 |
| **1** | `72HdutllHBZJ7WT1xVAAZT` | Kajra Re | Shankar | classical | 59 | 0.484 | 0.898 | 8.043100 | False | 2005 | 11604.0 |
| **2** | `7JGgKHHDgJCJkQCQxyHHdl` | Zara Zara - Lofi | Bombay Jayashri | classical | 54 | 0.608 | 0.638 | 3.657283 | False | 1984 | 124188.0 |
| **3** | `3YRj4jmwois2ctPnhwSwFo` | Vaseegara | Bombay Jayashri | classical | 68 | 0.695 | 0.293 | 4.985767 | False | 1972 | 124188.0 |
| **4** | `3tp3ij9dtY3CacQgd1OvRf` | Zara Zara - LoFi Chill | Bombay Jayashri | classical | 59 | 0.583 | 0.308 | 6.461933 | False | 1987 | 124188.0 |

### Univariate Analysis

<iframe
  src="assets/univariate_danceability.html"
  width="800"
  height="600"
  frameborder="0"></iframe>
  
**Distribution of Track Danceability:** The distribution is roughly bell-shaped and centered around a mean of `0.5`. Most songs fall between `0.4` and `0.75`, with fewer tracks at the extremes below `0.2` or above `0.9`.

### Bivariate Analysis

<iframe
  src="assets/danceability_vs_popularity.html"
  width="800"
  height="600"
  frameborder="0"></iframe>
  
**Danceability vs. Popularity Across Selected Genres:** Across all five genres, tracks with higher danceability tend to have higher popularity scores. Many of the `hip-hop` and `electronic` tracks are clustered in the upper-right region (`danceability > 0.6`, `popularity > 50`) while lower-danceability `classical` and `death-metal` tracks sit lower on the popularity scale.

#### Interesting Aggregate: Audio & Popularity Summary by Genre

| `track_genre` | `track_count` | `mean_popularity` | `median_popularity` | `mean_danceability` | `mean_energy` | `mean_acousticness` | `pct_explicit` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **electronic** | 1,000 | 44.32 | 48.0 | 0.65 | 0.69 | 0.18 | 12.00% |
| **hip-hop** | 990 | 38.05 | 58.0 | 0.74 | 0.68 | 0.20 | 31.72% |
| **death-metal** | 999 | 32.18 | 25.0 | 0.37 | 0.93 | 0.01 | 25.13% |
| **country** | 1,000 | 17.03 | 0.0 | 0.56 | 0.60 | 0.32 | 3.00% |
| **classical** | 933 | 13.52 | 3.0 | 0.38 | 0.20 | 0.92 | 0.00% |

**Significance of Grouped Table:** Grouping the dataset by `track_genre` shows that the five genres have completely different audio profiles and popularity patterns, which justifies why `track_genre` is a strong predictor for the models.

## Assessment of Missingness

### NMAR Analysis
I believe that **`followers`** (and **`artist_popularity`**) from the joined artist metadata is **NMAR** (Not Missing At Random). In the dataset, `83` tracks (`1.69%`) are missing artist follower counts because their primary artist was not present in `artists.csv`. Since `artists.csv` only indexes artists above a minimum visibility threshold on Spotify, an artist's follower count is missing *specifically because their true follower count is very low*. So the missingness of `followers` depends directly on the unobserved value of `followers` itself, making it **NMAR**.

To explain this missingness and make it **MAR** (Missing At Random), I could collect additional data like the independent distributor/label status or the total monthly listeners from the Spotify Web API, which would capture smaller and newer artists missing from the static CSV snapshot.

### Missingness Permutation Tests
Across the dataset, four columns contain missing values: `tempo` (`964` missing, or `19.59%`) and the three joined artist columns—`followers`, `artist_popularity`, and `artist_genres` (`83` missing each, or `1.69%`). To test whether missingness depends on other observed variables, I ran permutation tests (`1,000` repetitions each at the α = 0.05 significance level) comparing missing vs. non-missing rows against both `popularity` (using absolute difference in mean popularity) and `track_genre` (using Total Variation Distance, or TVD):

| Missing Column | Missing Count | Diff in Mean Popularity | p-val (vs. `popularity`) | TVD (vs. `track_genre`) | p-val (vs. `track_genre`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`tempo`** | 964 | 4.7738 | 0.000 | 0.2018 | 0.000 |
| **`followers`** | 83 | 1.2781 | 0.665 | 0.1749 | 0.011 |
| **`artist_popularity`** | 83 | 1.2781 | 0.665 | 0.1749 | 0.011 |
| **`artist_genres`** | 83 | 1.2781 | 0.665 | 0.1749 | 0.011 |

* **Missingness of `followers` (Artist Metadata):**
  * **Against `popularity`:** The observed difference in mean popularity between tracks with and without artist follower data is `1.2781`, with a **p-value of `0.665`** (p > 0.05). We fail to reject the null hypothesis so missingness of `followers` does not significantly depend on track `popularity`.
  * **Against `track_genre`:** The observed TVD is `0.1749`, with a **p-value of `0.011`** (p < 0.05). We reject the null hypothesis so missingness of `followers` is **MAR** with respect to `track_genre`, occurring at different rates across genres.
* **Missingness of `tempo`:**
  * Both tests result in **p-values of `0.000`** (`Diff in Mean Popularity = 4.7738`, `TVD = 0.2018`), meaning `tempo` missingness depends strongly on both `track_genre` and `popularity`.

<iframe
  src="assets/missing_followers_by_genre.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

**Percentage of Tracks Missing `followers` by Genre:** Breaking down `followers` missingness by genre shows why the genre permutation test is significant (p = 0.011): `electronic` tracks have the highest rate of missing artist profiles (`3.0%`), followed by `country` (`~1.8%`) and `death-metal` (`~1.6%`), whereas `hip-hop` (`~1.1%`) and `classical` (`~0.9%`) rarely lack primary artist records.

## Hypothesis Testing

To directly test the first part of my research question—whether more danceable songs tend to be more popular—I conducted a permutation test comparing **`danceability`** and **`popularity`** across all `4,922` tracks.

### Hypotheses, Test Statistic & Significance Level
* **Null Hypothesis (*H*₀):** There is no linear relationship between a track's `danceability` and its `popularity` score in the population.
* **Alternative Hypothesis (*H*₁):** More danceable tracks tend to have higher `popularity` scores.
* **Test Statistic:** **Pearson correlation coefficient (r)** between `danceability` and `popularity`. Because both variables are numeric and my alternative hypothesis specifically asks whether popularity increases with danceability, a one-sided test using r directly captures the strength and direction of that trend.
* **Significance Level:** **α = 0.05**

### Results & Conclusion
* **Observed Pearson Correlation (r):** `0.1989`
* **p-value:** `0.000`

Because the p-value (`0.000`) is well below our significance level of α = 0.05, we **reject the null hypothesis**. The data provides strong statistical evidence that higher `danceability` is positively associated with higher `popularity` on Spotify.

## Framing a Prediction Problem

### Problem Type & Response Variable
* **Prediction Problem Type:** **Regression** 
* **Response Variable (`popularity`):** I am predicting each track's Spotify **`popularity`** score (`0–100`). I chose `popularity` because it directly answers the second half of my research question—how well a song's audio and metadata features predict its popularity—while preserving Spotify's `0–100` scale rather than losing information by turning it into only two categories of "popular vs. unpopular".

### Evaluation Metric
* **Primary Metric — Root Mean Squared Error (RMSE):** I evaluate all models using **RMSE** (alongside **R²** for interpretability).
* **Why RMSE over other metrics:**
  * Because `popularity` is measured in points from `0` to `100`, RMSE is expressed in those exact same popularity points, making errors easier to interpret.
  * Compared to **Mean Absolute Error (MAE)**, RMSE penalizes large prediction misses more heavily—which is desirable here since predicting a viral hit (`popularity = 85`) as completely obscure (`popularity = 10`) is a much worse mistake than being off by a few points.

### Features Available at the "Time of Prediction"
To prevent data leakage, I simulate predicting a song's popularity **at the moment it is uploaded to Spotify, before it accumulates any streams**:
* **Included Features (Known at Upload):** Intrinsic audio features computed immediately by Spotify's audio analyzer (`danceability`, `energy`, `loudness`, `valence`, `tempo`, `acousticness`, `instrumentalness`, `liveness`, `speechiness`, `key`, `mode`, `time_signature`, `duration_min`) and basic release metadata (`track_genre`, `explicit`, `release_year`).

## Baseline Model

### Model Description & Feature Breakdown
For the baseline model, I built a **Multiple Linear Regression** pipeline (`LinearRegression` in `scikit-learn`) predicting `popularity` using an **80/20 train-test split**. 

The baseline model uses **5 features** total, broken down by variable type:
* **3 Quantitative Features:** `danceability`, `energy`, and `duration_ms`
* **1 Ordinal Feature:** `time_signature`
  * Encoded using **OrdinalEncoder** to preserve the natural ordering of beat counts.
* **1 Nominal Feature:** `track_genre` 
  * Encoded using **One-Hot Encoding** so the model treats genres as distinct categories without imposing an artificial numerical order.

### Baseline Performance
* **Training RMSE:** `22.8530`
* **Test RMSE:** `22.7193`
* **Test R²:** `0.2327`

**Model Evaluation**
This baseline model is a good starting point, but not a strong final predictor. Using just 5 basic features and a simple linear relationship leaves out key audio traits and nonlinear interactions between features and genres. As a result, a test RMSE of `22.7193` points on a `0–100` scale (R² = `0.2327`) only explains 23.3% of the variance in track popularity which shows it is not the strongest model that can be used for this dataset.

## Final Model

### Added Features & Transformations (Data Generating Process Justification)
To improve on my baseline model, I expanded the feature set to **11 features** and applied domain-motivated transformations that reflect how music is produced, released, and consumed on Spotify—without leaking any post-release popularity metrics:

* **Additional Audio Traits (`loudness`, `valence`, `tempo`, `acousticness`):** Commercial tracks are mastered louder (`loudness`), emotional tone (`valence`) and beat speed (`tempo`) drive playlist placement, and studio-produced tracks (`acousticness`) perform differently from traditional acoustic recordings.
* **Release Timing (`release_year`):** Spotify's popularity score weights recent streams heavily. Newer releases benefit from algorithmic discovery playlists, whereas older catalog songs split between evergreen classics and low-stream archival tracks.
* **Explicit Content (`explicit`):** Explicit lyrics reflect audience demographics and platform listening patterns across genres.
* **Normal Quantile Transformation on `duration_ms` (`QuantileTransformer(output_distribution='normal')`):** Track lengths are heavily right-skewed due to long classical movements and DJ mixes. Mapping `duration_ms` onto a normal distribution prevents extreme outliers from dominating split thresholds while preserving relative track-length order.
* **Degree-2 Polynomial & Interaction Features on `danceability` and `energy`:** High `energy` with low `danceability` appeals to a completely different audience than high `energy` with high `danceability`. Generating quadratic and interaction terms explicitly captures these joint acoustic effects.

### Modeling Algorithm & Hyperparameter Selection
* **Algorithm Chosen:** **`HistGradientBoostingRegressor`** inside a `scikit-learn` `Pipeline` + `ColumnTransformer`. Gradient-boosted decision trees sequentially correct residual errors from earlier trees and naturally model nonlinear thresholds and interactions across genres, release years, and audio traits.
* **Hyperparameter Selection Method:** I ran **5-fold Cross-Validation (`GridSearchCV`)** on the training set (`80%` of the data), optimizing **`neg_root_mean_squared_error`** across a 27-combination grid (`max_depth` in `[4, 6, 8]`, `learning_rate` in `[0.03, 0.07, 0.1]`, and `min_samples_leaf` in `[20, 50, 100]`) so all tuning stayed strictly isolated from the held-out test set.
* **Best Hyperparameters Found:**
  * `max_depth`: `8`
  * `learning_rate`: `0.07`
  * `min_samples_leaf`: `20`

### Final Model Performance vs. Baseline

| Model | Features & Transformations | Best 5-Fold CV RMSE | Test RMSE | Test R² |
| :--- | :--- | :--- | :--- | :--- |
| **Baseline (`LinearRegression`)** | 5 basic features | — | `22.7193` | `0.2327` |
| **Final (`HistGradientBoostingRegressor`)** | 11 features + quantile duration + degree-2 danceability/energy | `20.1930` | `20.2964` | `0.3876` |

**Improvement Over Baseline:** The tuned `HistGradientBoostingRegressor` improves Test RMSE from `22.7193` down to **`20.2964`** and increases Test R² from `0.2327` to **`0.3876`**. Furthermore, the Test RMSE (`20.2964`) closely matches the 5-fold CV RMSE (`20.1930`), confirming that the model generalizes well without overfitting.

## Fairness Analysis

To check whether my final `HistGradientBoostingRegressor` model performs equally well across different segments of music—or whether it systematically makes worse predictions on explicit tracks—I conducted a fairness permutation test on the test set.

### Groups, Evaluation Metric & Hypotheses
* **Group X vs. Group Y:** I divided the held-out test set into two groups based on **`explicit`** content:
  * **Group X (`explicit == True`):** Explicit tracks.
  * **Group Y (`explicit == False`):** Non-explicit tracks.
* **Evaluation Metric:** **Root Mean Squared Error (RMSE)** — the same primary regression metric used throughout Steps 5–7, measuring prediction error in popularity points (`0–100`) within each group.
* **Null Hypothesis (H₀):** My model is fair across explicit and non-explicit tracks—the prediction error (RMSE) for explicit tracks and non-explicit tracks comes from the same underlying error distribution, meaning any observed difference is due to random chance.
* **Alternative Hypothesis (H₁):** My model is unfair toward explicit tracks—its prediction error (RMSE) is significantly higher for explicit tracks than for non-explicit tracks.
* **Test Statistic:** **Signed Difference in Group RMSE** (`RMSE_explicit - RMSE_non-explicit`), testing whether explicit tracks suffer noticeably worse prediction accuracy than clean tracks.
* **Significance Level:** **α = 0.05** (using `5,000` random permutations of the `explicit` group labels on the test set).

### Results & Conclusion
* **Group X (`explicit == True`) Test RMSE:** `22.2741` (*n* = `112`)
* **Group Y (`explicit == False`) Test RMSE:** `20.0286` (*n* = `873`)
* **Observed Test Statistic (`RMSE_explicit - RMSE_non-explicit`):** `2.2455`
* **One-Sided *p*-value:** `0.0902`

**Conclusion:** Because the *p*-value (`0.0902`) is greater than our significance level of α = 0.05, we **fail to reject the null hypothesis**. Although explicit tracks have a slightly higher sample RMSE (`22.2741` vs. `20.0286`), the observed difference of `2.2455` points is consistent with random variation given the smaller sample size of explicit songs (*n* = `112`), providing no statistically significant evidence that our final model treats explicit tracks unfairly.
