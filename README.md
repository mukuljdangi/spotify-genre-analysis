# Explicit Energy: What Spotify's Audio Features Reveal About Genre

by Mukul Dangi

---

## Introduction

Spotify measures how every song sounds using a set of audio scores: how energetic it is, how danceable, how acoustic, and how much of it is spoken word. This project uses a dataset of **114,000** Spotify songs across 114 genres to see how much those numbers tell us about a song.

I'm focusing on five genres from different musical traditions: <u>jazz</u>, <u>EDM</u>, <u>hip-hop</u>, <u>country</u>, and <u>pop</u>. After cleaning, the data has **3,009** songs.

The project asks two questions:

1. Do explicit songs have higher energy than clean songs?
   - Explicit songs are often thought of as more intense. If that's true, the "explicit" label tells us something about how a song sounds, not just its lyrics.
2. Can we predict a song's genre from how it sounds?
   - Genre labels drive playlists and recommendations. A model that can guess genre from audio alone could help label new songs.

The columns I use:

| Column | Description |
|:---|:---|
| `track_genre` | The song's genre |
| `explicit` | Whether the song has explicit lyrics (True/False) |
| `energy` | How intense and active the song feels, from 0 to 1 |
| `danceability` | How suitable the song is for dancing, from 0 to 1 |
| `acousticness` | How likely the song is acoustic, from 0 to 1 |
| `speechiness` | How much spoken word is in the song, from 0 to 1 |
| `instrumentalness` | How likely the song has no vocals, from 0 to 1 |
| `valence` | How positive the song sounds, from 0 (sad) to 1 (happy) |
| `liveness` | How likely the song was recorded live, from 0 to 1 |
| `loudness` | Overall loudness in decibels |
| `tempo` | Speed in beats per minute (sometimes missing) |
| `mode` | 1 = major key, 0 = minor key |
| `duration_ms` | Song length in milliseconds |
| `release_date` | Release date (written as `YYYY-MM-DD`, `YYYY-MM`, or `YYYY`) |

---

## Data Cleaning and Exploratory Data Analysis

### Cleaning

1. Kept only the 5 genres.
   - The rest are outside my questions.
2. Dropped `Unnamed: 0`.
   - It's an old row number saved in the file, not information about songs.
3. Removed songs listed under two of my genres.
   - Spotify's genre labels come from playlists, so one song can be filed under two genres. A song with two "right answers" would confuse the model.
4. Removed repeated copies of the same song.
   - Many songs appear several times because they were released on several albums, like greatest-hits and playlist compilations. I treated rows with the same song name and artist as one song and kept one copy.
5. Created `release_year`.
   - `release_date` comes in three formats, because record labels report dates in different levels of detail. The year is the one part every row has. These dates belong to the album each copy appeared on, so some are clearly wrong (for example, "Country On" from 2022 is dated 1966) and should be read as rough.
6. Created `duration_min`.
   - Minutes are easier to read than milliseconds.
7. Left missing `tempo` values as missing.
   - They're real gaps, explored in the missingness section.

How this affected the analysis: the data went from **5,000** rows to **3,009** songs, so about a third of the rows were repeated copies. Without this step, popular songs would be counted several times in the averages, charts, and tests. It also matters for the model: if copies of one song landed in both the training and test sets, the model would be tested on songs it had already seen, and its accuracy would look better than it really is. Removing two-genre songs means every song connects to one single genre.

The first few rows of the cleaned data:

| track_name                        | track_genre   | explicit   |   energy |   danceability |   tempo |   release_year |
|:----------------------------------|:--------------|:-----------|---------:|---------------:|--------:|---------------:|
| 10,000 Hours (with Justin Bieber) | country       | False      |    0.63  |          0.654 |  89.991 |           2019 |
| Country On                        | country       | False      |    0.751 |          0.52  | 156.044 |           1966 |
| Die A Happy Man                   | country       | False      |    0.389 |          0.59  |     nan |           2015 |
| Something in the Orange           | country       | False      |    0.192 |          0.369 |     nan |           2019 |
| Country Girl (Shake It For Me)    | country       | False      |    0.904 |          0.644 | 105.969 |           2011 |

### Univariate Analysis

<iframe
  src="energy-hist.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

Most songs have medium-to-high energy: the middle half falls between about 0.49 and 0.79. There's a tail of low-energy songs, and most of them turn out to be jazz.

### Bivariate Analysis

<iframe
  src="energy-by-genre.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

EDM and hip-hop are by far more energetic genres while Jazz is by far the least, and country and pop sit in between. Since genres differ this much on a single score, we know audio features can help tell genres apart.

<iframe
  src="energy-by-explicit.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

Explicit songs have a higher median energy than clean songs, and fewer very low-energy songs. The hypothesis testing section checks whether this gap could just be chance.

### Interesting Aggregates

Median audio features for each genre:

| track_genre | energy | danceability | acousticness | speechiness | release_year |
|:---|---:|---:|---:|---:|---:|
| country | 0.65 | 0.56 | 0.20 | 0.03 | 1996 |
| edm | 0.76 | 0.66 | 0.07 | 0.05 | 2013 |
| hip-hop | 0.71 | 0.73 | 0.16 | 0.10 | 2012 |
| jazz | 0.35 | 0.53 | 0.77 | 0.04 | 1979 |
| pop | 0.61 | 0.63 | 0.34 | 0.05 | 2014 |

Average energy of clean (`False`) and explicit (`True`) songs in each genre, plus the share of each genre's songs that are explicit:

| track_genre | False | True | share_explicit |
|:---|---:|---:|---:|
| country | 0.622 | 0.674 | 0.048 |
| edm | 0.749 | 0.768 | 0.108 |
| hip-hop | 0.715 | 0.655 | 0.273 |
| jazz | 0.370 | 0.635 | 0.006 |
| pop | 0.600 | 0.610 | 0.065 |

What these tables show:

1. Each genre has its own sound profile.
   - Jazz is acoustic and older, hip-hop is the most danceable and wordy, and EDM is the most energetic.
2. Explicit songs are concentrated in certain genres.
   - More than a quarter of hip-hop songs are explicit, while almost no jazz songs are.
3. Genre may explain part of the explicit-energy gap.
   - Within hip-hop, explicit songs actually have lower energy than clean ones. So part of any explicit-vs-clean gap may come from which genres explicit songs belong to.

---

## Assessment of Missingness

Only one column has missing values: `tempo` is missing for about **20%** of songs.

### NMAR Analysis

I don't believe any column in this dataset is NMAR. `tempo` is the only column with meaningful missingness, and the data itself argues against NMAR.

1. Why `tempo` is not NMAR
   - NMAR would mean a song's tempo is missing because of what its tempo actually is (for example, a beat too irregular for Spotify to measure). But before removing repeated copies, **632** songs appeared more than once, and for **45%** of them, tempo was recorded on one copy and missing on another. Every copy of a song has the same real tempo, so the missingness can't be caused by the tempo value itself.
2. What it depends on instead
   - The tests below show tempo missingness depends on genre, so it looks MAR (missing at random, depending on another column).
3. What additional data would explain it further
   - Information about how each row was collected, such as which album or playlist it came from and when it was added to the dataset. If missing tempos cluster in certain sources, that would explain the missingness more fully.

### Missingness Dependency

I used permutation tests to check which other columns the missingness of `tempo` depends on, with a significance level of **0.05**.

1. Genre: tempo missingness depends on it.
   - I compared the distribution of genres for songs with and without a missing tempo, using the total variation distance (TVD) as the test statistic, since genre is categorical. The observed TVD was **0.129** and the p-value was **about 0.0**, so I **reject the null**. Jazz songs are missing tempo about **31%** of the time, compared to about **16%** for EDM.
2. Song length: tempo missingness does not depend on it.
   - I compared the average length of songs with and without a missing tempo, using the absolute difference in means. The observed difference was only **0.07 minutes** (about 4 seconds) and the p-value was **0.16**, so I **fail to reject the null**. Song length doesn't appear to affect whether tempo is recorded.

<iframe
  src="tempo-missing-by-genre.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

<iframe
  src="tempo-genre-tvd.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

The red line (the observed TVD) is far to the right of every TVD that random shuffling produced.

---

## Hypothesis Testing

Question: do explicit songs have higher energy than clean songs?

1. Null hypothesis
   - Explicit and non-explicit songs have the same distribution of energy, and any observed difference is due to random chance.
2. Alternative hypothesis
   - Explicit songs have higher energy, on average, than non-explicit songs.
3. Test statistic: mean energy of explicit songs minus mean energy of non-explicit songs
4. Significance level: **0.05**
5. Method: permutation test, shuffling the explicit labels 1,000 times
6. Result: **reject the null hypothesis**
   - Explicit songs averaged about **0.060** more energy. None of the 1,000 shuffles produced a difference that large, so the p-value is **about 0.0**. The data are consistent with explicit songs being more energetic on average.

<iframe
  src="hypothesis-test.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

This doesn't show that explicit lyrics cause higher energy. As the aggregates tables showed, explicit songs are concentrated in certain genres, so genre may be a confounder.

---

## Framing a Prediction Problem

1. Prediction problem: predict a song's genre from how it sounds
   - Multi-class classification as we use 5 genres.
2. Response variable: `track_genre`
   - Genre labels drive playlists and recommendations, so guessing genre from sound alone could help label new songs.
3. Metric: accuracy
   - The 5 genres are fairly close in size (481 to 646 songs each), so accuracy isn't misleading, and every wrong guess is equally bad. 
4. Only information known when a song is released
   - Audio features, length, the explicit label, and the release date are all known at release.

I split the data once into 75% training songs and 25% unseen test songs. Both models use the same split.

---

## Baseline Model

The baseline is a decision tree (`max_depth=5`) inside a single sklearn Pipeline, using three features:

1. `energy` and `danceability`
   - Two quantitative features, used as-is.
2. `explicit`
   - One nominal feature (True/False), one-hot encoded.

There are no ordinal features.

Performance: about **37%** accuracy on the test songs (46% on the training songs).

That's better than random guessing, which would get about 20% with 5 genres. But it isn't a good model yet. Pop, EDM, and hip-hop all have similar energy and danceability, so these features alone can't tell them apart.

---

## Final Model

Features added (all known at release):

1. More audio features: `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `valence`, `liveness`, `duration_ms`, and `mode` (one-hot encoded)
   - Each describes a different part of how a genre sounds. For example, speechiness picks out rap, and acousticness picks out jazz.
2. Engineered feature: release year, pulled out of `release_date` with a `FunctionTransformer`
   - Genres come from different eras: the median jazz song is dated 1979, the median EDM song 2013. The dates are rough (see Cleaning), but they still carry era information, and the model can't use the raw date text directly.
3. Engineered feature: "tempo is missing" (0/1), plus tempo with gaps filled in using the median from the training songs
   - The missingness analysis showed that tempo is missing much more often for jazz, so the missingness itself is a clue about genre.

Model and tuning:

1. Algorithm: random forest
   - It averages many decision trees, so it overfits less than one deep tree.
2. Hyperparameters: `max_depth` in [5, 10, 15, 20, None] and `n_estimators` in [50, 100, 200]
   - `max_depth` sets how many questions each tree can ask, and `n_estimators` is the number of trees.
3. Method: `GridSearchCV` with 5-fold cross-validation on the training songs only
   - The best combination was **`max_depth=20`** with **`n_estimators=200`**.

Performance: test accuracy rose from **37%** (baseline) to **64%** (final model) on the same unseen test songs.

<iframe
  src="confusion-matrix.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>

Jazz is the easiest genre to identify. Pop and country are the hardest: the model finds only about half of the pop songs, since pop overlaps with EDM, hip-hop, and country.

---

## Fairness Analysis

Question: does the final model perform worse for explicit songs than for clean songs?

1. Group X: explicit songs. Group Y: clean songs.
   - The hypothesis test found explicit songs sound different, so it's worth checking whether the model handles them equally well.
2. Evaluation metric: accuracy
   - With 5 genres, precision is a separate number for each genre, so accuracy gives one comparable number per group.
3. Null hypothesis
   - The model is fair. Its accuracy is roughly the same for explicit and clean songs, and any difference is due to random chance.
4. Alternative hypothesis
   - The model is unfair. Its accuracy is lower for explicit songs.
5. Test statistic: accuracy(explicit) − accuracy(clean). Significance level: **0.05**.
   - Lower values support the alternative.
6. Result: **fail to reject the null hypothesis**
   - The model was **59%** accurate on explicit songs and **65%** on clean songs. The p-value was **about 0.15**, which is above 0.05, so this gap could plausibly be due to chance. I don't find strong evidence that the model performs worse for explicit songs, though the explicit group is small (about 80 test songs), so a real difference would be hard to detect.

<iframe
  src="fairness.html"
  width="700"
  height="450"
  frameborder="0"
></iframe>
