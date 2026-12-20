# Document Classification of Disaster Tweets

**DATA 607 – Data Acquisition and Management · Project 4**
M.S. in Data Science · CUNY School of Professional Studies · Fall 2026
**Author:** Sarah Abdelrahman · **Instructor:** Professor Darwin Gomez

[![View Report](https://img.shields.io/badge/Report-GitHub%20Pages-2ea44f)](https://sarahcunyms2026-source.github.io/data607-project4-disaster-tweets/project4_disaster_tweets_final.html)
[![RPubs](https://img.shields.io/badge/Report-RPubs-blue)](https://rpubs.com/SarahMSDS/data607-project4-disaster-tweets)
![R](https://img.shields.io/badge/Language-R-276DC3)

---

## Overview

During floods, fires and earthquakes, emergency teams and crisis-mapping volunteers need to find the few useful messages among thousands of irrelevant ones. That's hard because disaster words are often used casually ("this song is *fire*", "my inbox *exploded*").

This project trains classifiers that predict whether a tweet describes a **real disaster (1)** or **not (0)**. It evaluates them on tweets the models have never seen. As a **GIS extension**, it maps the tweets the best model flags as disasters.

## Live Report

| Version | Link |
|---|---|
| GitHub Pages | [project4_disaster_tweets_final.html](https://sarahcunyms2026-source.github.io/data607-project4-disaster-tweets/project4_disaster_tweets_final.html) |
| RPubs | [data607-project4-disaster-tweets](https://rpubs.com/SarahMSDS/data607-project4-disaster-tweets) |

## Data

- **Source:** Kaggle, *Natural Language Processing with Disaster Tweets* (`train.csv`, about 7,600 hand-labeled tweets)
- **Access:** read from a [public copy on Hugging Face](https://huggingface.co/datasets/VuduVations/disaster_tweets), so you don't need a Kaggle login
- **Columns used:** `text` (document), `target` (label), `location` (geocoded for the map)

Duplicate tweets and tweets that appear with both labels are removed before modeling.

## Methods

1. **Text cleaning:** remove URLs, @mentions, HTML entities and emojis; keep hashtag words; lowercase; remove stop words, punctuation and numbers
2. **Stemming:** *flooding*, *flooded* and *floods* all become *flood*
3. **Train/test split:** a stratified 20% hold-out test set
4. **Document-term matrix:** binary word features, with the vocabulary built from the training set only (no leakage)
5. **Models**
   - **Naive Bayes** (`e1071`, Laplace smoothing)
   - **Lasso logistic regression** (`glmnet`, penalty chosen by 10-fold cross-validation)
6. **Evaluation:** accuracy, precision, recall and F1 against an "always not disaster" baseline, plus confusion matrices and an error analysis

## Results

Both models clearly beat the baseline. **Naive Bayes achieved the best F1 score on the held-out test set (F1 = 0.749).** Most remaining errors come from context: disaster words used as metaphors, and real events described in plain words. A bag-of-words model can't tell these apart. The full metrics and confusion matrices are in the report.

## GIS Extension

The test tweets the model flags as disasters are geocoded from the users' profile locations with OpenStreetMap's Nominatim service (through `tidygeocoder`). They're displayed on an interactive **Leaflet** map that includes:

- switchable base maps: Light gray (Esri), Streets (OpenStreetMap) and Satellite (Esri), with no API key required
- project layers: correct predictions, false alarms, a density heatmap and marker clusters
- popups with the tweet text, a legend, a scale bar, a minimap, fullscreen and reset-view controls

## Repository Contents

| File | Description |
|---|---|
| `project4_disaster_tweets_final.Rmd` | Complete, reproducible R Markdown code |
| `project4_disaster_tweets_final.html` | Knitted report with the interactive map |
| `Project 4 Approach - Sarah Abdelrahman Final.pdf` | Approach document |
| `geocoded_locations.csv` | Cached geocoding results (speeds up re-knitting) |

## How to Reproduce

1. Clone or download this repository.
2. Install the required packages in R:
   ```r
   install.packages(c("tidyverse", "tidytext", "tm", "SnowballC", "e1071",
                      "glmnet", "Matrix", "tidygeocoder", "leaflet",
                      "leaflet.extras", "htmltools", "scales"))
   ```
3. Open `project4_disaster_tweets_final.Rmd` in RStudio and click **Knit**.

The data loads automatically, so no login or API key is needed. If `geocoded_locations.csv` is in the same folder, geocoding is skipped.

## Limitations and Next Steps

- **Bag of words ignores context.** Bigrams, TF-IDF weighting or context-aware models (word embeddings, transformers) could help.
- **Profile location ≠ event location.** Real crisis mapping would use GPS-tagged tweets or geoparsing of place names inside the tweet text.
- **Geocoding is approximate.** Ambiguous names ("Paris") and countries ("USA") are placed at a best-guess center point.
- **Only part of the data can be mapped,** because many profiles have no usable location.

## References

- Kaggle. *Natural Language Processing with Disaster Tweets.* https://www.kaggle.com/competitions/nlp-getting-started
- Silge, J. & Robinson, D. (2017). *Text Mining with R.* O'Reilly.
- Friedman, J., Hastie, T. & Tibshirani, R. (2010). Regularization paths for generalized linear models via coordinate descent. *Journal of Statistical Software*, 33(1).
- Cambon, J. et al. (2021). tidygeocoder: An R package for geocoding. *Journal of Open Source Software*, 6(65).
- OpenStreetMap contributors; Esri basemaps; Leaflet for R (`leaflet`, `leaflet.extras`).

---

*Created for DATA 607 at the CUNY School of Professional Studies, Fall 2026.*
