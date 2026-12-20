# DATA 607 Project 4: Document Classification of Disaster Tweets

Sarah Abdelrahman · CUNY SPS · Fall 2026

Classifies tweets from Kaggle's *Natural Language Processing with Disaster Tweets* dataset as real disasters or not. It compares Naive Bayes and lasso logistic regression on a held-out test set. As a GIS extension, the tweets the model flags as disasters are geocoded and shown on an interactive Leaflet map.

**Report:** https://rpubs.com/SarahMSDS/data607-project4-disaster-tweets

## Files
- `project4_disaster_tweets_final.Rmd`: full code
- `project4_disaster_tweets_final.html`: knitted report
- `Project 4 Approach - Sarah Abdelrahman Final.pdf`: approach document
- `geocoded_locations.csv`: cached geocoding results (speeds up knitting)

## How to run
Open the Rmd in RStudio and click **Knit**. The data loads from a public copy on Hugging Face, so you don't need a login or API key.
