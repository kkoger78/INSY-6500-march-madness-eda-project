# March Madness Project — Data Sources and Documentation

## 1. Overview

This document describes the datasets used in our NCAA Men's March Madness Exploratory Data Analysis (EDA) project for INSY 6500.

**Project collaborators:** Kedrian and A.J.

**Project repository:** https://github.com/kkoger78/INSY-6500-march-madness-eda-project

Our research examines historical NCAA tournament outcomes, team performance statistics, tournament seeding, upsets, and statistical relationships associated with advancing through the tournament.

We combine team-level basketball statistics with historical NCAA game results to conduct exploratory analysis and evaluate statistical models.

The project currently contains **11 shared CSV datasets** maintained in our private GitHub repository.

This document records:

- Dataset sources and purposes.
- Available records and variables.
- How datasets are used in the analysis.
- Data preparation and integration considerations.
- Known limitations and assumptions.
- Reproducibility and collaboration practices.

---

## 2. Primary Data Sources

### Source A — Kaggle: March Madness Basketball Statistics

**Original dataset:** `March Madness Data.csv`

**Platform:** Kaggle

**Reported source:** [March Machine Learning Mania 2026](https://www.kaggle.com/competitions/march-machine-learning-mania-2026)

**Project version:** `March_Madness_Data_Clean_Selected_Data_Points.csv`

**Records:** 8,680

**Selected columns:** 41

#### Description

This dataset contains historical college basketball team-season information, including offensive and defensive performance rankings, shooting statistics, turnover rankings, team characteristics, conference affiliations, tournament seeding, and postseason-related information.

The original dataset contains substantially more variables than the 41 selected for our project.

We created a reduced dataset containing variables relevant to our research questions.

The dataset was obtained from Kaggle as part of our March Madness project data collection. The project team identifies March Machine Learning Mania 2026 as its source; the precise provenance of the additional team-level statistics within the Kaggle materials has not been independently verified.

#### Selected Variables

Our project includes variables such as:

- Season.
- Team name and conference.
- Adjusted Offensive Efficiency Rank.
- Adjusted Defensive Efficiency Rank.
- Adjusted Tempo Rank.
- Effective Field Goal Percentage Rank.
- Turnover Percentage Rank.
- Three-Point Shooting Rankings.
- Opponent Shooting Rankings.
- Tournament Seed.
- Tournament Region.
- Selected team and postseason descriptors.

#### Purpose

This dataset provides team-level statistical characteristics needed to explore differences between tournament winners and losers.

It supports analyses involving:

1. Offensive efficiency and tournament outcomes.
2. Defensive efficiency and tournament outcomes.
3. Shooting and turnover statistics.
4. Statistical advantages associated with tournament upsets.
5. Comparisons between statistical models and seed-based approaches.

#### Important Distinction

The original dataset contains explicitly labeled pre-tournament statistics, including:

- `Pre-Tournament.RankAdjOE`
- `Pre-Tournament.RankAdjDE`
- `Pre-Tournament.RankAdjEM`
- `Pre-Tournament.RankAdjTempo`

These pre-tournament columns were not included among the selected 41 variables used in the initial Round 1 analysis.

Their presence provides an opportunity for future work examining the impact of statistical measurement timing.

The current analysis does not assume that all selected rankings were recorded before tournament games.

### Source B — Kaggle: March Machine Learning Mania 2026

**Dataset:** March Machine Learning Mania 2026

**Platform:** Kaggle

**Source:** https://www.kaggle.com/competitions/march-machine-learning-mania-2026

The competition provides historical NCAA men's and women's basketball game data for statistical analysis and prediction.

Our project uses the men's basketball files.

The NCAA tournament and regular-season CSV filenames in our repository correspond to those distributed through the competition.

#### Purpose

These datasets supply historical game outcomes, tournament seeds, team identifiers, and additional basketball information.

We use them to construct and validate game-level analyses, identify winning teams, compare opponents, and examine tournament outcomes.

#### Source Relationship

Both the original team-level basketball statistics and the NCAA competition files were identified by the project team as originating from the same Kaggle source.

They are documented separately because they contain different types of information and serve different analytical purposes.

The basketball statistics dataset supplies team-season rankings and characteristics.

The NCAA competition files supply game results, bracket information, identifiers, and other historical records.

---

## 3. Shared Dataset Inventory

The following files are currently stored in the project repository.

| File | Records | Purpose |
|---|---:|---|
| `March_Madness_Data_Clean_Selected_Data_Points.csv` | 8,680 | Selected team-level statistical rankings and attributes |
| `MNCAATourneyCompactResults.csv` | 2,585 | Historical NCAA tournament game outcomes |
| `MNCAATourneyDetailedResults.csv` | 1,449 | Detailed NCAA tournament game statistics |
| `MNCAATourneySeedRoundSlots.csv` | 776 | Tournament seed and round-slot relationships |
| `MNCAATourneySeeds.csv` | 2,694 | Historical tournament seed assignments |
| `MNCAATourneySlots.csv` | 2,653 | Historical tournament bracket slots |
| `MRegularSeasonCompactResults.csv` | 198,577 | Historical regular-season game outcomes |
| `MRegularSeasonDetailedResults.csv` | 124,529 | Detailed regular-season game statistics |
| `MTeamConferences.csv` | 13,753 | Historical conference membership |
| `MTeamSpellings.csv` | 1,178 | Alternative team-name spellings |
| `MTeams.csv` | 381 | Team identifiers and names |

**Total shared CSV files: 11**

The record counts reflect the project files verified in Google Colab. They are not intended as permanent record counts for future Kaggle releases.

### Dataset Availability

All 11 files are already available in the shared GitHub repository.

Both collaborators use the same source files.

**Do not upload additional copies of these datasets for individual analysis notebooks.**

---

## 4. Dataset Descriptions

### 4.1 Team-Level Basketball Statistics

**File:** `March_Madness_Data_Clean_Selected_Data_Points.csv`

This is the primary statistical dataset used to characterize teams.

It includes 8,680 records and 41 selected variables.

Each record represents team information associated with a particular season.

The dataset supports comparisons of team performance rankings and tournament characteristics.

### 4.2 NCAA Tournament Results

**Files:**

- `MNCAATourneyCompactResults.csv`
- `MNCAATourneyDetailedResults.csv`

These files contain historical NCAA tournament game outcomes.

The compact results contain core game information, including winning and losing teams and scores.

The detailed results provide additional statistical measurements for games where detailed data are available.

They support outcome labeling, opponent comparisons, historical upset analysis, and model evaluation.

### 4.3 Tournament Seeds and Bracket Structure

**Files:**

- `MNCAATourneySeeds.csv`
- `MNCAATourneySlots.csv`
- `MNCAATourneySeedRoundSlots.csv`

These datasets describe how teams are seeded and positioned in tournament brackets.

They support:

- Identifying favorites and underdogs.
- Comparing seed differences.
- Organizing matchups by tournament round.
- Evaluating seed-based expectations.

### 4.4 Regular-Season Results

**Files:**

- `MRegularSeasonCompactResults.csv`
- `MRegularSeasonDetailedResults.csv`

These datasets contain historical NCAA Division I men's regular-season game results.

The compact data summarize game outcomes, while the detailed data include additional performance statistics.

These files may support future feature engineering, regular-season statistical summaries, and pre-tournament model development.

### 4.5 Team Names and Conference Information

**Files:**

- `MTeams.csv`
- `MTeamSpellings.csv`
- `MTeamConferences.csv`

These datasets support team identification, name standardization, and historical conference classification.

They are particularly useful when integrating information from different sources that use different naming conventions.

For example, a team may be represented by a numeric TeamID in NCAA game results but by a written name in the team-level statistical dataset.

Name and identifier matching should be verified before analyzing combined records.

---

## 5. Data Preparation and Cleaning

Data preparation is documented in the respective round analysis notebooks.

The initial Round 1 notebook includes procedures for:

1. Loading the selected dataset.
2. Inspecting dataset dimensions and variable types.
3. Identifying missing values.
4. Checking for duplicate records.
5. Evaluating data quality.
6. Preparing historical tournament records.
7. Matching teams across data sources.
8. Constructing game-level comparisons.
9. Engineering matchup-level statistical differences.
10. Validating the resulting analysis dataset.

### Main Dataset Validation

The selected statistical dataset contains:

- **8,680 records.**
- **41 variables.**

The initial missing-values assessment identified **2,706 records** with at least one missing value.

Missingness is not evenly distributed across variables.

Some historical statistics have substantially more missing values than others.

The notebook documents cleaning decisions rather than automatically deleting all records with missing information.

### Historical Analysis Scope

The initial First Round analysis evaluates historical NCAA tournament results covering the 2002–2024 tournament seasons, excluding 2020 because the NCAA tournament was canceled.

Not every source file covers exactly the same years or contains the same variables.

Analyses should apply the appropriate season and completeness filters for their specific research questions.

---

## 6. Data Integration

Our analysis combines information from separate datasets using season, team identifiers, standardized team names, and tournament characteristics.

### Integration Considerations

**Team identifiers**

NCAA competition datasets commonly identify teams using numeric TeamIDs.

Our selected statistical dataset also contains written team names.

These identifiers may require mapping before records can be combined.

**Season alignment**

Team performance statistics must be matched with tournament outcomes from the same season.

**Historical coverage**

Some statistics and game-level datasets are available for different historical periods.

**Duplicate records**

Unintended duplicate matches can cause incorrect game counts or distort model results.

**Outcome validation**

Final game outcomes should be verified against the historical tournament results data.

The individual notebooks document the integration and validation procedures used for each round.

---

## 7. Statistical Measurement Timing and Potential Data Leakage

### Important Methodological Limitation

The selected team-level statistical rankings may reflect end-of-season performance instead of values captured before NCAA tournament games began.

Some rankings may therefore include statistical information from tournament games that occurred after the outcomes being analyzed.

This creates the possibility of **data leakage** when those variables are used to classify historical games.

### Implications for the Round 1 Analysis

The existing Round 1 analysis evaluates historical relationships and compares statistical models against tournament seeding.

The combined model achieved approximately **77.95% accuracy** on its historical test dataset.

However, because the measurement timing of all ranking features has not been verified, this result should be interpreted as **retrospective classification performance** rather than confirmed pre-tournament forecasting accuracy.

The result remains useful for studying historical statistical associations, but it should not be presented as proof that the same accuracy would have been achieved before those tournaments occurred.

### Future Improvements

Future analyses could use:

- Verified pre-tournament statistical snapshots.
- Regular-season-only team statistics.
- Features constructed from games played before Selection Sunday.
- Time-aware validation procedures.
- Additional independent tournament seasons.

The original basketball statistics dataset contains explicitly labeled pre-tournament fields that may support further investigation.

### Postseason Outcome Variables

Variables describing tournament advancement or final postseason achievements should not be used as predictors of earlier tournament outcomes.

These may include:

- Final Four participation.
- Tournament championship indicators.
- Tournament winner flags.
- Postseason advancement outcomes.

Such information should be treated as descriptive metadata or outcome variables rather than pregame predictors.

---

## 8. Exploratory Data Analysis and Modeling

Our analytical approach includes:

### Descriptive Analysis

Summarizing team characteristics, historical outcomes, and tournament seeding.

### Statistical Comparisons

Examining differences between winning and losing teams.

### Upset Analysis

Investigating characteristics associated with lower-seeded teams defeating higher-seeded opponents.

### Feature Engineering

Creating matchup-level variables that represent differences between opponents.

### Predictive Modeling

Evaluating statistical relationships using historical tournament outcomes.

### Model Comparison

Comparing statistical models against seed-based expectations.

### Limitations and Interpretation

All findings should be interpreted in the context of their data sources, historical coverage, variable definitions, and measurement timing.

The individual analysis notebooks contain the calculations, figures, and detailed conclusions.

---

## 9. Reproducibility

The project is designed so both collaborators can reproduce analyses using the same shared source files.

### Shared Repository

All active CSV datasets are maintained in:

https://github.com/kkoger78/INSY-6500-march-madness-eda-project

### Google Colab Integration

Each analysis notebook can use the existing GitHub Dataset Setup code to retrieve the shared CSV files into its Google Colab runtime.

The setup uses a personal GitHub access token stored securely in Colab Secrets.

The token is not stored in the notebook or repository.

### Standard Dataset Directory

The Colab setup places downloaded CSV files in:

`/content`

Analysis notebooks can use:

```python
from pathlib import Path

project_folder = Path.cwd()
```

### Clean Runtime Verification

Before final submission, each notebook should execute successfully from a fresh Colab runtime.

Successful execution should confirm that the required data sources are accessible and that the expected processing steps complete.

### GitHub Version History

Changes to notebooks and source files are recorded through GitHub commits.

Collaborators should use descriptive commit messages and avoid unnecessary file duplication.

---

## 10. Shared Data Management

Our project follows these data management principles:

1. Maintain one authoritative version of each shared dataset.
2. Reuse existing datasets across all tournament rounds.
3. Do not duplicate source files for different notebooks.
4. Coordinate corrections to shared data.
5. Preserve source filenames where practical.
6. Record substantive data changes in GitHub commits.
7. Keep personal access tokens and credentials outside the repository.
8. Verify any new data source before incorporating it into the analysis.

### Adding New Data

If additional data become necessary:

1. Identify the original source.
2. Document the source URL and purpose.
3. Confirm that the dataset is not already available.
4. Review any applicable usage or redistribution restrictions.
5. Upload the dataset to GitHub if permitted and appropriate.
6. Update this documentation.
7. Verify that the relevant notebooks can load the new file.

---

## 11. Additional Limitations

### Dataset Completeness

Some variables have missing observations, particularly for historical seasons.

### Differences in Historical Coverage

Not all datasets span identical seasons or contain consistent measurements.

### Team Name Matching

Joining records from separate data sources may require manual or automated team-name standardization.

### Ranking Definitions

Different statistical providers may calculate basketball performance rankings using different formulas and conventions.

### Temporal Consistency

A team's season-ending statistics may not accurately represent its performance before the tournament.

### Historical Generalization

Relationships observed in earlier tournament seasons may not remain stable in future seasons.

### Model Evaluation

Historical testing evaluates model performance within the available dataset and assumptions. It does not by itself establish prospective forecasting reliability.

These limitations should be considered when interpreting findings across tournament rounds.

---

## 12. Data Source References

### Kaggle — March Machine Learning Mania 2026

**Source:** https://www.kaggle.com/competitions/march-machine-learning-mania-2026

The project team identified this Kaggle competition as the source of the data collected for the project.

The NCAA tournament and regular-season files correspond to the competition's historical basketball datasets.

**Files used:**

- `MNCAATourneyCompactResults.csv`
- `MNCAATourneyDetailedResults.csv`
- `MNCAATourneySeedRoundSlots.csv`
- `MNCAATourneySeeds.csv`
- `MNCAATourneySlots.csv`
- `MRegularSeasonCompactResults.csv`
- `MRegularSeasonDetailedResults.csv`
- `MTeamConferences.csv`
- `MTeamSpellings.csv`
- `MTeams.csv`

### Team-Level Basketball Statistics

**Reported source:** Kaggle — March Machine Learning Mania 2026

**Original downloaded file:** `March Madness Data.csv`

**Project-selected version:** `March_Madness_Data_Clean_Selected_Data_Points.csv`

The selected file was created from the original basketball statistics dataset by retaining 41 variables relevant to our analysis.

Although the project team identifies the same Kaggle source for both sets of files, the exact origin of the additional team-level ranking data within the original Kaggle materials has not been independently established.

### Project Analysis

The team's transformations, visualizations, statistical comparisons, and model evaluations are documented in the analysis notebooks maintained in this repository.

---

## 13. Documentation Maintenance

This document should be updated when:

- A new dataset is added.
- An existing dataset is corrected or replaced.
- The provenance of a dataset is confirmed or clarified.
- A new measurement limitation is identified.
- Major changes are made to the project's analytical methods.

New tournament-round notebooks do not require duplicating this documentation unless they introduce additional data sources or materially different assumptions.

The purpose of this file is to maintain a single reference describing the shared data used throughout the project.

---

## Summary

Our March Madness EDA project combines historical NCAA tournament results, regular-season game information, tournament seeding, and team-level basketball performance rankings.

The project currently uses **11 shared CSV datasets** stored in a private GitHub repository.

The project team reports obtaining the datasets from Kaggle's March Machine Learning Mania 2026 materials.

Each tournament round is analyzed in a separate Jupyter notebook, with all notebooks referencing the same shared source data.

This documentation supports data transparency, reproducibility, collaboration, and appropriate interpretation of the analytical findings.

**Project repository:** https://github.com/kkoger78/INSY-6500-march-madness-eda-project
