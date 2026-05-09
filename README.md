# Steam Marketplace — Video Game Market Analysis

## Project Overview
This project conducts an exploratory data analysis (EDA) of the Steam games marketplace
on behalf of **Ubisoft**, a French video game publisher planning a new game release.
The goal is to understand the video game ecosystem and identify today's market trends.

---

## Dataset
- **Source**: Steam API via AWS S3
- **Path**: `s3://full-stack-bigdata-datasets/Big_Data/Project_Steam/steam_game_output.json`
- **Size**: ~55,000+ games
- **Format**: Semi-structured JSON (nested schema)

| Field | Description |
|---|---|
| `data.name` | Game name |
| `data.publisher` | Publisher name |
| `data.developer` | Developer name |
| `data.genre` | Comma-separated genres |
| `data.price` / `data.initialprice` | Final and initial price (in cents) |
| `data.discount` | Discount percentage |
| `data.positive` / `data.negative` | Positive and negative review counts |
| `data.ccu` | Peak concurrent users |
| `data.owners` | Estimated ownership range |
| `data.release_date` | Release date (string) |
| `data.platforms` | Windows / Mac / Linux availability |
| `data.languages` | Supported languages (comma-separated) |
| `data.required_age` | Minimum age requirement |

---

## Project Structure

```
├── steam_eda.ipynb    # Main Databricks/PySpark notebook
└── README.md
```

---

## Methodology

### 1. Data Loading & Flattening
- Load semi-structured JSON from S3
- Unpack nested `data` struct using `data.field_name` syntax
- Filter on `type = 'game'` to exclude DLCs, soundtracks and software

### 2. Cleaning
- Parse release dates with multiple formats using `try_to_timestamp`
- Extract `required_age` with `regexp_extract` to handle non-numeric values
- Compute `total_reviews`, `pos_ratio`, `is_free` as derived columns
- Split and explode `genre` and `languages` comma-separated strings

### 3. Analysis Levels

#### Macro Analysis
- Most prolific publishers
- Best rated games (min. 500 reviews)
- Releases per year — Covid impact
- Price distribution and discount presence
- Most represented languages
- Age restriction breakdown

#### Genre Analysis
- Most represented genres (`Indie` excluded — business model, not gameplay)
- Genres with best positive review ratio
- Publisher genre preferences
- Most lucrative genres by average price

#### Platform Analysis
- Overall Windows / Mac / Linux availability
- Genre × platform affinity

#### Bonus Insights
- Price vs. user satisfaction correlation
- Top genre evolution over time (2010–2023)
- Self-published vs. external publisher split
- Peak CCU by genre as a popularity proxy

---

## Key Findings

- **Indie dominates** by volume but is a business label, not a genre — excluded from genre charts
- **Windows is king** — 90%+ of games support Windows only
- **Most games are priced under $20** — the market is heavily indie/casual
- **English is overwhelmingly the most supported language** — big opportunity in Asian markets
- **Action and Adventure** are the top gameplay genres by volume and engagement
- **Covid (2020-2021)** caused a visible dip in new releases
- **For Ubisoft**: Action-Adventure genre, $30-60 pricing, Windows-first, broad language support

---

## Requirements

```bash
# Runs on Databricks (PySpark pre-installed)
# No additional pip installs required
```

---
