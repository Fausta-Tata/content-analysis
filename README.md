# Fan Engagement & Content Performance of SM Entertainment Artists

Which YouTube content performs best around a comeback, and when should it be posted?
This project analyses 6,000+ videos from 7 SM Entertainment group channels to help a **marketing / content team** make data-based decisions.

> **Dashboard:** 
![alt text](dashboard/dashboard_preview.png)

## Business question

How do video format (Shorts vs Long), comeback timing, and upload time relate to reach and engagement, and what should a content team do differently?

Specific questions:
1. Do videos perform differently before, during, and after a comeback?
2. Does upload day or hour matter?
3. How concentrated are views in a few videos?
4. Has per-video performance changed from 2025 to 2026?

## Key findings

- **Shorts dominate uploads (78.6%)** and their volume grew from ~166 to ~254 per month in 2026, while Long videos stayed flat (~55-59 per month).
- **Long videos benefit most from comeback momentum.** Median relative views per day is ~1.3x baseline in the pre and during phases, then ~0.9x after. The pattern holds after adjusting for video age.
- **Comebacks change the tail of Shorts, not the typical Short.** Viral Shorts (relative VPD > 10) are ~7% of uploads during and after a comeback, vs 1.9% before and 3.1% in break. Median Shorts performance stays near 1.0x.
- **Upload timing matters little.** The one clear pattern: Shorts posted at night or in the morning (KST) underperform by ~25%.
- **Views are highly concentrated.** The top 10% of videos hold 61% of all views.
- **Engagement per viewer is flat** across phases, days, and time slots. Comebacks and timing affect reach, not interaction.
- **Raw trends are misleading.** Median views per day rises 3-4x from 2025 to 2026, but this is a video-age effect: age-adjusted values are flat.

### Recommendations

- Plan key Long-form content (MVs, dance practices, performance videos) for the weeks before and during a release.
- Keep Shorts steady year-round; their typical performance does not depend on the comeback phase.
- Avoid posting Shorts at night or in the morning (KST). Anywhere between 12:00 and 23:59 performs similarly.
- Do not use a single viral video as the benchmark for typical performance.
- Test other upload hours for Long videos. 94% are posted in the evening, so the data cannot say whether other times would work better.

Full analysis and tables: [`notebooks/02_eda_analysis.ipynb`](notebooks/02_eda_analysis.ipynb)

## Data

| Source | Content | Collection |
|---|---|---|
| YouTube Data API v3 | Title, publish time, duration, views, likes, comments for every upload since 2025-01-01 | `src/collect.py` |
| Release table (manual) | Release name, date, and type for each group, 2025-2026 | `src/releases.py` |

- **Scope:** aespa, RIIZE, Hearts2Hearts, NCT 127, NCT DREAM, NCT WISH, WayV (official channels).
- **Period:** uploads from 2025-01-01 to the collection date.
- **Size:** 6,164 videos, 6,086 kept after excluding videos under 7 days old.
- **Release table:** compiled by hand from public sources. Verify dates against official sources before reuse.

## Method

1. **Collection:** pull all uploads per channel through the API (uploads playlist), stop at the cutoff date.
2. **Cleaning:** parse dates and durations, handle hidden comment counts, classify video type.
3. **Feature engineering:**
   - `views_per_day` = views / video age at collection time
   - `engagement_pct` = (likes + comments) / views (likes only if comments are disabled)
   - `relative_vpd` = views per day divided by the median of the same group and video type (1.0 = typical video)
   - `rel_vpd_age_adj` = same, but compared only within the same age quartile
   - `phase` = position relative to the nearest main release (R): pre (R-30 to R-1), during (R to R+14), post (R+15 to R+56), break (everything else)
4. **Analysis:** medians instead of means (data is right-skewed), group-level breakdowns with small cells (n < 30) flagged, Kruskal-Wallis test across phases, robustness check for video age.

Definitions and assumptions:
- **Video type:** the API has no Shorts flag, so videos of 180 seconds or less are labelled "Shorts". About 96% of them are 60 seconds or less.
- **Main releases:** single albums, mini albums, studio albums, and selected digital singles with full promotion. Remixes, OSTs, and promotional singles are excluded.
- **Timestamps** are converted from UTC to KST (UTC+9).

## Limitations

- YouTube only. TikTok and Instagram are not covered, because their official APIs do not give access to public accounts of other creators.
- Results are descriptive patterns, not causal proof. Videos cluster around 28 releases, so the effective sample is much smaller than 6,086 videos.
- Content type is not controlled, so timing and phase effects may partly reflect what was posted.
- Age adjustment uses coarse quartiles. The most recent months and releases are not interpreted.
- Group-level results for NCT 127 (1 main release) and WayV (2) are weak.
- Phase windows (30 / 14 / 56 days) and including digital singles as main releases are assumptions. No sensitivity check was run.
- Title-based content categories were tried and dropped: titles are ambiguous, and 94% of Shorts titles contain only the group and song name.

## Future work

- Label promotional content by matching song titles in video titles to the release table.
- Sensitivity check on phase windows and the main-release definition.
- Add TikTok and Instagram if API access or a compliant data source becomes available.
- Weekly follower snapshots to build a time series for forecasting.

## Project structure

```
marketing-analysis-sm/
├── config.py                  # paths, cutoff date, channel IDs, phase windows
├── src/
│   ├── collect.py             # pull video data from the YouTube API
│   └── releases.py            # build the release table
├── notebooks/
│   ├── 01_cleaning.ipynb      # cleaning and video type labelling
│   └── 02_eda_analysis.ipynb  # feature engineering and analysis
├── data/
│   ├── raw/                   # raw API output and release table (never edited by hand)
│   └── processed/             # cleaned data and dashboard tables
│       └── dashboard/            
├── dashboard/                 # dashboard file or screenshots
├── .env.example               # template for the API key
├── requirements.txt
└── README.md
```

## How to run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Add your YouTube API key (copy .env.example to .env and fill it in)
YOUTUBE_API_KEY=your_key_here

# 3. Collect data (run from the project root)
python src/releases.py
python src/collect.py

# 4. Run the notebooks in order
#    notebooks/01_cleaning.ipynb  ->  notebooks/02_eda_analysis.ipynb
```

The YouTube Data API has a free daily quota (10,000 units), which is enough for this project. Collected view counts are a snapshot, so re-running gives slightly different numbers.

## Tech stack

Python (pandas, NumPy, SciPy), YouTube Data API v3, Jupyter, Power BI 

## Disclaimer
This is an Independent portfolio project using public YouTube data. Not affiliated with, or endorsed by, SM Entertainment. 