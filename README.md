# The $9 Line: What Changed After NYC Started Congestion Pricing
Group: Kuch Bhi, Devansh Sharma and Darsh Shani.

**Project Link**: https://observablehq.com/@ds8953/the-9-line-what-changed-after-new-york-started-congestion-pricing

CS-GY 6313 Information Visualization, NYU Tandon, Fall 2026.

On January 5, 2025, New York started charging most cars $9 to drive into Manhattan below 60th Street. We look at what changed after that: vehicle entries, bus speeds, how drivers time their trips around the price, and subway use. Each change is compared with a group outside the zone and with matched days in 2024. These comparisons are descriptive. We don't claim the toll alone caused any change.

Our audience is policymakers and the public in U.S. cities that are thinking about congestion pricing.

## Questions

- Q1. How have vehicle entries into the zone changed, by crossing and time of day?
- Q2. How have weekday bus speeds inside the zone changed compared with bus speeds outside it?
- Q3. How do vehicle entries change around the 5 AM and 9 PM toll-price changes, and what share stays on excluded roads?
- Q4. How did subway entries inside the zone change compared with the outer boroughs, and how much of that trend was there before the toll?
- Q7. Comparing 2025 with 2026, which changes held up and which faded?
- "Not being covered" Q5 (where new subway riders come from) and Q6 (horn complaints and crashes).


## What's in this repo 
```
Milestone_2/       our Milestone 2 report (data analysis and sketches)
Milestone_3/       link to a snapshot of the notebook as submitted for Milestone 3
Milestone_4/       our Milestone 4 written report
data/raw/          the downloaded data
data/processed/    tables made from the raw data
src/fetch_data.py  downloads the raw data
src/matching.py    matches each 2025-26 day to a 2024 day
src/process.py     makes the processed tables
```
## How to run it

You need Python 3.10 or newer.
```
pip install -r requirements.txt
python src/process.py       # rebuilds data/processed
python src/fetch_data.py    # optional: downloads data/raw again
```
The subway file is saved as `.csv.gz` to stay under GitHub's size limit. The scripts read it as is.

## Data
Each link below opens the dataset page.

| ID | Dataset                                    | Link                            |
|---|---|---|
| D1 | MTA Congestion Relief Zone Vehicle Entries | https://data.ny.gov/d/t6yz-b64h |
| D2 | MTA Bridges and Tunnels Hourly Crossings   | https://data.ny.gov/d/ebfx-2m7v |
| D3 | MTA Central Business District Bus Speeds   | https://data.ny.gov/d/r6db-kkzj |
| D4 | MTA Subway Hourly Ridership, 2020 to 2024  | https://data.ny.gov/d/wujg-7c2s |
| D4 | MTA Subway Hourly Ridership, 2025 on       | https://data.ny.gov/d/5wq4-mkjj |
| D5 | MTA Central Business District Geofence     | https://data.ny.gov/d/srxy-5nxn |
| S1 | MTA Vehicle Miles Traveled in the CBD      | https://data.ny.gov/d/jbxx-kxff |
| S2 | MTA CBD Taxi and For-Hire Vehicle Speeds   | https://data.ny.gov/d/6p29-6xqn |

The gray land on the Q4 Visualization subway map is the NYC Department of City Planning borough boundary file, saved as data/raw/nyc_boroughs.geojson. It is only used as a background.

## Processed tables

| File                                       | Question | Each row is |
|---|---|---|
| `matching_rule_all_days.csv`               | all      | a 2025-26 day and its matched 2024 day |
| `q1_entries_daily_by_crossing.csv`         | Q1       | one entry point on one day |
| `q1_entries_monthly_by_crossing_class.csv` | Q1       | one entry point, vehicle type and month |
| `q1_heatmap_weekday_hour.csv`              | Q1       | one weekday and hour |
| `q1_heatmap_by_crossing_weekday_hour.csv`  | Q1       | one entry point, weekday and hour |
| `q1_baseline_tunnels_vs_other_monthly.csv` | Q1       | one month and group, vs matched 2024 days |
| `q1_crossings_since_2019_monthly.csv`      | Q1       | one month and group, 2019 to 2026 |
| `baseline_check_d1_vs_d2_monthly.csv`      | baseline | one tunnel and month, D1 vs D2 |
| `baseline_vmt_monthly.csv`                 | baseline | one area and month |
| `q2_bus_speed_monthly.csv`                 | Q2       | one month, area and day type |
| `q2_bus_speed_weekday_by_hour.csv`         | Q2       | one area and hour |
| `q3_toll_clock_weekday_cars.csv`           | Q3       | one 10-minute block of the day |
| `q3_excluded_share_monthly.csv`            | Q3       | one entry point and month |
| `q4_stations_tagged.csv`                   | Q4       | one station and its area |
| `q4_subway_by_area_monthly.csv`            | Q4       | one area and month, vs matched 2024 days |
| `q4_placebo_2024_vs_2023_monthly.csv`      | Q4       | one area and month, 2024 vs 2023 |
| `q4_station_pct_change_map.csv`            | Q4       | one station |
| `q4_station_monthly.csv`                   | Q4       | one station and month, vs matched 2024 days |
| `q7_scorecard.csv`                         | Q7       | one measure, group and period |
| `q7_daily_crossings_vs_2024.csv`	         | Q7	    | one crossing group on one day, vs its matched 2024 day
| `q7_daily_subway_vs_2024.csv` 	         | Q7	    | one subway area on one day, vs its matched 2024 day

## How days are matched

A 2025 day is compared with the day 364 days earlier, and a 2026 day with the day 728 days earlier, so the weekday is always the same. Holidays are matched to the same holiday in 2024. If a normal day would land on a 2024 holiday, we use the week before instead (or the week after, or two weeks before, so the match always stays in 2024). A 2024 day can be used twice when a nearby day was moved off a holiday, so both sides always compare the same number of days. Monthly data is compared with the same month in 2024. The monthly sources (bus speeds and vehicle miles) count all of January 2025, including the four days before tolling started. Vehicle miles end in June 2026, so Q7 compares January to June of each year for them. The Q4 check (2024 vs. 2023) uses a plain 364-day weekday comparison with no holiday adjustments, and leaves out December 30 and 31, 2024, whose pairs would land in 2024. Everything stops at 30 September 2026.


## Milestones

- **Milestone 2 (data analysis and sketches):** the `Milestone_2` folder.

- **Milestone 3 (first draft, D3 visualizations, submitted Nov 16):** the `Milestone_3` folder, which links a saved snapshot of the notebook as it was submitted.

- **Milestone 4 (second draft):** the `Milestone_4` folder.

- **Milestone 5 (Final Summary Write-up):** the live Observable notebook: https://observablehq.com/@ds8953/the-9-line-what-changed-after-new-york-started-congestion-pricing

  How to view it:
  1. Open the link in any web browser. You don't need an account or any installs.
  2. Read from top to bottom. The notebook has an introduction, then for each question: the question, the D3 chart, a "What the visualization shows" section and an answer. After the questions come the conclusion, the division of responsibilities, what changed since Milestone 3, data and code, and the AI use statement.
  3. Use the buttons, menu and checkboxes above each chart, and hover over points, cells and stations to see exact numbers. On the subway map, scroll to zoom, drag to move and double-click to reset.
  4. The D3 code for each chart is hidden by default so the notebook is easier to read. To see it, open the notebook in Observable and expand the cell above each chart. All the code is also in this repository.


## Division of responsibilities and contributions

The team divided responsibility between the data and initial visualization implementation, and the Milestone 4 analysis, communication, and presentation work.

**Devansh Sharma** led data collection and preprocessing, the date-matching logic, processed-table preparation, and the initial D3 visualizations and interactive controls for Milestone 2 and Milestone 3. Also maintained the initial notebook and repository implementation.

**Darsh Shani** led the Milestone 4 report preparation, the interpretation and explanation of findings, the incorporation of instructor feedback, and the documentation. He also took responsibility for notebook presentation refinements and coordinating the Milestone 4 review.

For Milestone 5 we split the final write-up, the poster and the presentation equally. Throughout the project we chose the questions together and reviewed and tested every milestone before submitting it.

## AI use

We used Claude Opus 5.5 and ChatGPT Sol (GPT-6.1) to help generate initial template and baseline visualization code for the notebook’s retained analyses: Q1 (vehicle entries), Q2 (bus speeds), Q3 (entries around toll-price changes and excluded-road shares), Q4 (subway fare entries), and Q7 (comparison of observed changes across years). Claude was our main AI tool for work on the notebook; ChatGPT also supported the starting code and review process.
We used both Claude and ChatGPT to talk through how to compare days fairly: going back 364 days for 2025 and 728 days for 2026 so the weekday always matches, matching holidays to the same holiday in 2024, and what to do when a normal day lands on a 2024 holiday. We decided the final rule ourselves, including which extra days count as holidays (Christmas Eve, New Year’s Eve and the day after Thanksgiving) and keeping every match inside 2024. Claude wrote the initial matching.py code from that rule. We checked sample dates by hand against a calendar, then fixed edge cases we found: late-December days whose match fell outside 2024, and the pairs used in the 2024 vs. 2023 subway check.
Both team members developed and fine-tuned the starting code themselves, added project-specific inputs, and experimented with code parameters, visualization settings, and alternative implementations through trial and error. After completing our implementation, we shared it with Claude and ChatGPT for proofreading, checks of the results and explanations, and help identifying and debugging possible issues. AI assistance therefore included starting code, later review, and debugging suggestions; the team’s contributions included building on that code, adapting it to the project, experimenting with implementations, and deciding on the submitted version.
ChatGPT also assisted with M4 report preparation and explanatory wording, reviewed the submitted notebook against the instructor’s feedback, checked the main interactive controls, and drafted revision instructions and this disclosure for team review.


