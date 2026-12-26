# Marketing Campaign Performance Dashboard

An Excel dashboard that analyses 500 marketing campaigns across 5 channels and 4 regions (10 December 2024 to 10 June 2025).

## Problem Statement
The marketing budget is spread across Facebook, Google Ads, Instagram, LinkedIn and Twitter, but returns differ by campaign. This project answers:
1. How much did we spend, and what did we earn back?
2. Which channels and regions give the best return?
3. How do users move from impressions to clicks to conversions?
4. How do spend and revenue change month by month?

## Dataset
`Marketing_Campaign_Data.xlsx` has one row per campaign: ID, date, channel, region, budget, spend, impressions, clicks, conversions and revenue.

## Tools
Microsoft Excel: tables, calculated columns, PivotTables, charts and slicers.

## Workflow
1. **Raw data:** kept unchanged in `Raw_Data` (500 rows, no missing values or duplicate campaign IDs).
2. **Preparation:** `Clean_Data` adds CTR, CPC, CPA, ROAS, Profit, Profit Margin and Year-Month.
3. **Analysis:** `Pivots` summarises the data by month, channel and region.
4. **Dashboard:** `DashBoard` shows KPI cards, charts, a conversion funnel and slicers for Channel, Region and Month.

| Metric | Formula |
|---|---|
| CTR | Clicks / Impressions |
| CPC | Spend / Clicks |
| CPA | Spend / Conversions |
| ROAS | Revenue / Spend |
| Profit | Revenue − Spend |

## Dashboard Screenshots
### Full dashboard
![Full dashboard](screenshots/Full_Dashboard.png)

### Filtered view (using slicers)
![Filtered dashboard](screenshots/Dashboard_Filtering.png)

## Key Insights
| Spend | Revenue | Profit | ROAS | CTR | CPC | CPA | Conversions |
|---|---|---|---|---|---|---|---|
| $3.13M | $6.55M | $3.42M | 2.09 | 2.91% | $1.73 | $16.98 | 184.5K |

![Key_Insights](screenshots/Key_Insights.png)

- **Instagram returns the most per dollar** (ROAS 2.29, CPA $15.57), followed by Facebook (2.25).
- **Twitter is the weakest channel** (ROAS 1.83, CPA $19.00), although it has the second-highest spend.
- **LinkedIn has the highest spend** ($652K) but a below-average ROAS (1.97).
- **South and West** (ROAS 2.16) perform better than North (2.03) and East (2.01).
- **About 1 in 3 campaigns lost money** (158 of 500 earned less than they spent).
- **157 campaigns spent more than their budget**, although total spend stayed below total budget.
- **April had the highest spend** ($649K) but a ROAS of only 1.89. December and June are partial months.
- **Funnel:** 2.91% of impressions became clicks, and 10.17% of clicks became conversions.

## Recommendations
1. **Test moving about 10% of Twitter spend to Instagram.** At current ROAS this would add roughly $30K revenue. This is an estimate, since returns may fall as spend rises.
2. **Review loss-making campaigns** and pause or redesign those that stay below a ROAS of 1.
3. **Improve LinkedIn and Twitter targeting and creatives** to bring down CPA.
4. **Set budget alerts** so overspending is caught while a campaign is running.
5. **Study the best combinations,** such as Facebook–North (ROAS 2.74) and Instagram–South (2.54), and test their approach elsewhere.

## How to Use
Download the workbook, open it in desktop Excel, go to `DashBoard` and use the slicers to filter.

## Limitations
The data does not include campaign objective, audience or creative, so it shows where performance differs but not why.
