# Video Game Sales Analysis (MySQL)

End-to-end SQL analysis of **16,717 video game records** to find which genres, platforms, publishers and regions drive sales.

## Business Questions
- Which games, genres, platforms and publishers sell the most?
- How do preferences differ between North America, Europe and Japan?
- How did sales change across release years?
- Are higher critic scores associated with higher sales?
- How concentrated is the market?

## Dataset
`Video_Games_Sales_as_at_22_Dec_2016.csv` contains game name, platform, release year, genre, publisher, regional and global sales, critic and user scores, developer and rating. Sales are in **million units**.

## Tools and SQL Skills
MySQL 8 and MySQL Workbench. Data cleaning, type conversion, aggregations, `GROUP BY` / `HAVING`, `CASE`, subqueries, CTEs and window functions (`RANK`, `LAG`, `SUM() OVER`).

## Data Cleaning
- Removed records with a missing game name
- Converted blank and unavailable values to `NULL`
- Converted year, score and count columns to numeric types
- Validated row counts and `NULL` values after cleaning

## Key Findings

| Area | Finding |
|---|---|
| Market | 8,917.88M units sold. North America 4,400.84M, Europe 2,424.14M, Japan 1,297.40M, Other 791.26M |
| Top game | Wii Sports (82.53M), followed by Super Mario Bros. (40.24M) |
| Genre | Action 1,745.27M, Sports 1,332.00M, Shooter 1,052.94M, Role-Playing 934.40M |
| Region | Action leads in North America and Europe; Role-Playing leads in Japan |
| Platform | PS2 has the highest total (1,255.64M); Game Boy has the highest average per title (2.61M, minimum 50 titles) |
| Publisher | Nintendo leads in total (1,788.81M) and average per title (2.53M, minimum 50 titles) |
| Publisher share | Top 5 publishers hold 52.9% of sales; Nintendo alone holds 20.1% |
| Trend | Sales by release year peaked in 2008 (671.79M) |
| Concentration | The top 10 entries (game and platform) account for 4.13% of sales |

### Critic Score vs Sales

| Critic score | Average sales per title |
|---|---:|
| 90 and above | 2.83M |
| 75 to below 90 | 1.00M |
| 60 to below 75 | 0.43M |
| Below 60 | 0.27M |

Higher scores are associated with higher sales. This does not prove that scores cause sales.

## Recommendations
1. **Plan by region:** prioritise Role-Playing titles for Japan and Action titles for North America and Europe.
2. **Invest in quality:** allow time for testing and polish, since well-reviewed titles tend to sell more.
3. **Look beyond totals:** compare average sales per title when assessing platforms and publishers.
4. **Choose partners carefully:** smaller studios can evaluate large publishers for market reach.

## Limitations
- The data ends in December 2016 and does not describe today's market.
- Later years may be incomplete, so the decline after 2008 should be read with caution.
- Records without a release year are excluded from year-wise analysis.

## How to Run
1. Create the `video_game` database and import the CSV into a table named `video_games`.
2. Run `video-game-sales-analysis.sql` section by section in MySQL Workbench.

## Project Files
```text
video-game-sales-analysis/
├── README.md
├── Video_Games_Sales_as_at_22_Dec_2016.csv
└── video-game-sales-analysis.sql
```

## Author
**Nikhil Khamgal** | [GitHub](https://github.com/nikhil-khamgal)
