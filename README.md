# Helldivers 2 Community Crisis Analysis

A descriptive analysis of reviews, player activity and followers of Helldivers 2 around the May 2024 announcement of a mandatory PlayStation Network (PSN) account requirement for PC players. Built with Power BI, Power Query and Excel.

## Project Overview

In May 2024 the announcement of a PSN account requirement for PC players was followed by a large wave of negative reviews. The project compares three public time series: daily review counts, monthly player activity and daily follower counts, and looks at how they moved before, during and after that period.

## Objectives

* Describe the evolution of player activity from February 2024 to May 2026.
* Describe the evolution of review volume and sentiment around May 2024.
* Check whether follower growth changed around the controversy.
* State what the available data can and cannot say about the effect of the controversy.

## Dataset

Public data collected from [SteamDB](https://steamdb.info/app/553850/charts/), covering player activity, review counts and follower growth.
| File in `data/` | Content | Period | Rows |
| --- | --- | --- | --- |
| `DATASET REVIEWS.csv` | Daily positive and negative review counts (negative values stored as negative numbers) | 2024-02-09 to 2026-06-02 | 845 |
| `DATASET PLAYERS.csv` | Monthly average and peak players, plus a "Last 30 Days" row | February 2024 to May 2026 | 29 |
| `DATASET FOLLOWERS.csv` | Daily follower count | 2023-05-25 to 2026-06-01 | 1,104 |

The reviews file has gaps: 103 days without a positive count and 495 days without a negative count. They are not complete on the same days (for example, positives are missing on 4 and 5 May 2024, the days with the most negative reviews).

## Tools

* Power BI and Power Query
* Excel

## Charts

The Power BI dashboard brings together the main indicators analyzed in this project: overall community sentiment, review activity and player activity over time.

![Helldivers 2 Community Crisis Analysis Dashboard](images/helldivers2_dashboard.png)

## Key Findings

**Player activity (monthly average players)**

* It fell from 274,304 in February 2024 to 142,854 in April 2024, a drop of 47.9% before the controversy. It then fell to 65,221 in May, 41,638 in June and 23,928 in July 2024 (91.3% below February).
* After July 2024 the monthly average stayed between about 22,000 and 77,000, with temporary rises (for example 56,735 in December 2024 and 76,474 in February 2026). In May 2026 it was 30,661, 88.8% below February 2024.
* The monthly peak went from 333,751 in April 2024 to 125,574 in May 2024.

**Review volume and sentiment (daily)**

* Negative reviews rose from 853 on 2 May 2024 to 62,477 on 3 May, 114,303 on 4 May and **154,651 on 5 May**, the highest day.
* Positive reviews peaked at **207,675 on 6 May 2024**, the day after the negative peak. Both series returned to low levels within days.
* Over the whole period, 62.8% of the counted reviews are positive (914,589 of 1,455,515). That figure depends heavily on 6 May: it is 57.8% without that day, and it ignores the days with missing counts.

**Followers**

* The follower count kept growing: 332,799 on 2 May 2024 and 342,898 on 10 May 2024.

**What the data supports**

* Player activity declined from its post-launch peak, with the downward trend already visible before the May 2024 PSN controversy.
* The controversy coincided with an exceptional wave of negative Steam reviews, showing a clear deterioration in community sentiment.
* The available data does not establish that the PSN controversy caused an unusual decline in player activity. The observed decrease must be considered in the context of the game's post-launch lifecycle.
* Review sentiment and player activity reflect different aspects of the community and should not be treated as interchangeable indicators.

## Observations for further analysis

* Review counts and player activity move on different time scales (days against months), so they should be tracked in separate windows.
* Attributing the player decline to the controversy would need a baseline, such as the expected post-launch decline or the trend of comparable titles, which this project does not include.
* The missing review counts limit the reliability of aggregated sentiment shares and should be considered when interpreting the results.

## Repository Structure

```text
Helldivers-2-Community-Crisis-Analysis/
|
+-- data/          three public CSV files
+-- dashboard/     Power BI file (.pbix) and preview image
+-- documents/     project report (PDF)
+-- presentation/  presentation (PowerPoint)
+-- images/        dashboard screenshot and individual chart images
```

## Limitations

* **No causal inference.** There is no comparison group or baseline; the data shows a timeline, not an effect.
* **The decline started before the controversy** (47.9% between February and April 2024).
* **Missing review counts** (103 positive, 495 negative) make aggregated shares uncertain; the 62.8% depends on a single day.
