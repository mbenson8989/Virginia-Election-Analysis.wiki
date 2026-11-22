# Start Here: What This Virginia Analysis Is (Plain-Language Guide)

Welcome! If you've never seen this project before, this page is for you. It takes a few minutes to read and explains what you're looking at, where the numbers came from, and how to check them yourself.

> **\*A quick note on the asterisks:** any 2026 number marked with \* is **unofficial**. The Virginia State Board of Elections had not certified the November 3, 2026 results when this analysis was run (files published on the Department of Elections site on Nov 19, 2026), so those vote counts can still change. The 2022 numbers, and the 2021 and 2025 governor numbers, are official, certified results.

## Where the numbers come from

**All data and numbers come directly from the Virginia Department of Elections' official website.** Nothing was estimated, borrowed from another state, or taken from a news outlet or third party. The sources are:

- **US House results by county and independent city, 2022:** the Department of Elections' [results site, 2022 November General](https://results.elections.virginia.gov/vaelections/2022%20November%20General/), including its turnout and registration statistics pages.
- **US House results by county and independent city, 2026\*:** the Department of Elections' [results site, 2026 November General](https://enr.elections.virginia.gov/) (unofficial), including its turnout and voter registration files.
- **Governor results by county and independent city, 2021 and 2025:** the Department of Elections' [historical elections database](https://historical.elections.virginia.gov/) (2021) and results site (2025).

The only non-election number used is **county population**, from the [U.S. Census Bureau](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv). It's used only to list localities from largest to smallest. It doesn't enter any calculation.

One thing that is different in Virginia: **Virginia doesn't register voters by party.** Other states in this project compare votes to the share of registered Democrats. Virginia has no such number, so this analysis uses a stand-in: the Democratic share of the governor vote in the odd-numbered year just before each midterm (2021 for 2022, 2025 for 2026). It is labeled a stand-in (a "proxy") everywhere. It is **not** a count of registered Democrats.

## See the data for yourself

You don't have to take anyone's word for it. The **Virginia County PDF** is in the sidebar. It lists all 133 localities (95 counties and 38 independent cities) in one table: the Democratic baseline, Democratic votes and total ballots for 2022 and 2026\*, and how each one changed.

- [Virginia County PDF Information](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Virginia-County-PDF-Information) explains each column.
- [Download the PDF directly](https://raw.githubusercontent.com/mbenson8989/Virginia-Election-Analysis/main/pdf/Virginia_133_Locality_Democratic_Baseline_and_Vote_Change.pdf)

## What this is, and what it isn't

This analysis is a **hypothesis, not a settled conclusion**. It points to patterns in the official numbers that raise questions worth asking. It does not prove fraud, and it says nothing about who did what or why. Plenty of ordinary things move these numbers too: different candidates, crossover voting, turnout, and a strong Democratic year in 2025.

If election manipulation exists, it is likely **multifaceted**, meaning several methods working together rather than one single trick. This analysis is **one lens** on that larger question. It looks at a single kind of pattern: how the Democratic share of the House vote compares with a Democratic baseline, locality by locality. Other lenses, such as audits, records requests, and on-the-ground observation, would be needed to explain any pattern found here.

## The story behind the numbers

Numbers alone don't tell you why someone went looking. Morissa's hypothesis write-up tells the story of what she thinks is going on and why this method matters, so the figures on these pages have context:

**[Read Morissa's hypothesis write-up: The Election Equation. And Plan (Nov 21, 2026)](https://moebenson.substack.com/p/the-election-equation-and-plan)**

You can find more of her writing on [Morissa Benson's Substack](https://moebenson.substack.com/).

The method began in Nebraska, with an audit of a single small county. That is the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit), where Democratic votes for governor went up even though the number of registered Democrats went down.

## What you're looking at: the method in plain terms

The method is called **reverse-factoring**: you start from the final results and work backward to see what they imply, then check whether the result follows the pattern the rest of the state follows.

**1. Pick a baseline for each locality.** Normally this would be the share of registered voters who are Democrats. Virginia has no party registration, so we use the Democratic share of the most recent governor vote (2021 or 2025). Call it **D**.

**2. Compare the House vote to the baseline.** Take the Democratic share of the US House vote in that locality and subtract D. The difference is the **surplus**, called **S**, measured in percentage points. A positive surplus means the Democratic candidates did better in the House race than the baseline would predict.

**3. Look for the pattern, then work backward.** Across all 133 localities, surplus and baseline tend to line up along a straight line. Fitting that line tells us what a "typical" Virginia locality looks like. Localities far above or below the line are the ones worth a closer look. Working backward, a locality's distance from the line can be turned back into a number of votes, to show roughly how big the difference is. That figure describes the size of a pattern. It is not a count of any particular ballots.

### What the Virginia numbers show

Statewide, using official figures for 2022 and unofficial figures for 2026\*:

| | 2022 | 2026\* |
|---|---|---|
| Democratic US House votes | 1,572,296 | 2,156,783\* |
| Total US House votes | 3,047,729 | 3,654,176\* |
| Democratic share of the House vote | 51.59% | 59.02%\* |
| Baseline D (Democratic share of prior governor vote, stand-in) | 48.64% (2021) | 57.58% (2025) |
| Surplus S (House share minus D) | +2.95 points | +1.44 points\* |
| Registered voters | 6,106,090 | 6,514,124 |

- Statewide, the Democratic House share rose by **7.43 points\*** while the baseline rose by **8.94 points**, so the surplus got a little smaller.
- Locality by locality, the change in surplus from 2022 to 2026* split both ways: it rose in 68 localities and fell in 65.
- **Over-ballot check:** in 2026\*, no locality had more Democratic plus Republican votes than ballots cast.

### How Morissa derived these numbers

1. The raw files were downloaded straight from the Department of Elections' site and saved unchanged.
2. Each locality's figures were calculated with the steps above. Every locality was handled the same way, and only Virginia's own data was used.
3. **Two independent verification passes** were run before anything was published. Each pass re-read the original Department of Elections files with different code and recalculated every figure from scratch. Both passes matched **5,320 of 5,320** figures (133 localities × 40 figures each), with **0 discrepancies**.
4. The county PDF got its own check as well: all **3,216 of 3,216** cells were compared with figures recalculated from the raw files, and every one matched.

A few honest limitations: Virginia's 2022 turnout report is incomplete, so these pages use total votes cast in the US House race as the denominator in both years. Ten of the 11 congressional districts had different nominees in 2026 than in 2022. And the baseline is a stand-in, not registration, so Virginia results are not directly comparable to states that have party registration.

## Where to go next

- [Home](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Home): the statewide summary and key findings
- [Bottom-Up Reverse Math](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Reverse-Math): the full calculation, locality by locality
- [Floor and Ceiling Localities](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Floor-and-Ceiling): the localities at the top and bottom
- [Locked Virginia Formula](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Locked-Virginia-Formula): the fitted equation
- [Graphs](https://github.com/mbenson8989/Virginia-Election-Analysis/wiki/Graphs): charts of the same numbers
- [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit): where the method began
- All data, scripts and verification reports: [the GitHub repository](https://github.com/mbenson8989/Virginia-Election-Analysis)
