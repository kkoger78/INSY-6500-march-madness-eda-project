# NCAA March Madness EDA Project

## Project Overview

This repository contains our NCAA Men's March Madness Exploratory Data Analysis (EDA) project for **INSY 6500**.

**Project Collaborators:** Kedrian and A.J.

### Project Objective

Our goal is to analyze historical NCAA Men's Basketball Tournament results to identify statistical factors associated with tournament success and evaluate whether team performance metrics can improve predictions beyond traditional tournament seeding.

Our analysis will examine tournament outcomes across multiple rounds, from the First Round through the National Championship.

As we complete each round, we will create a separate Jupyter notebook to organize our research, calculations, visualizations, and predictive models.

At the end of the project, we may combine the findings into a final notebook or written report.

### How We Collaborate

We use two platforms:

- **GitHub:** Stores our notebooks, datasets, documentation, and project history.
- **Google Colab:** Allows us to write, edit, execute, and update Python notebooks directly in a web browser.

We do not need to install Python or Git on our computers.

**Our workflow is: GitHub → Google Colab → Analyze → Save/Commit to GitHub.**

Changes made in Colab are not automatically synchronized to GitHub. We must save and commit notebook changes back to the shared repository.

---

# 1. Project Repository and File Organization

## Shared GitHub Repository

https://github.com/kkoger78/INSY-6500-march-madness-eda-project

This repository is private. Only invited collaborators can access its contents.

`kkoger78` is Kedrian's GitHub username and identifies the account that owns the shared repository.

Each collaborator uses their own GitHub and Google accounts.

## Notebook Organization

We will maintain **one Jupyter notebook for each tournament round**.

### Planned Notebook Structure

| Notebook | Analysis |
|---|---|
| `KK_First_Round_Analysis.ipynb` | First Round |
| `Second_Round_Analysis.ipynb` | Second Round |
| `Sweet_16_Analysis.ipynb` | Sweet 16 |
| `Elite_8_Analysis.ipynb` | Elite Eight |
| `Final_Four_Analysis.ipynb` | Final Four |
| `Championship_Analysis.ipynb` | National Championship |
| `Final_March_Madness_Analysis.ipynb` | Optional combined analysis |

These are planned filenames. Notebooks will be created as we begin each new round.

The first-round notebook is already completed and serves as our reference for future notebooks.

### Why We Use Separate Notebooks

This structure allows us to:

1. Keep each round's analysis organized.
2. Divide responsibilities between collaborators.
3. Work on different tournament rounds simultaneously.
4. Troubleshoot individual analyses without rerunning unrelated notebooks.
5. Reuse the same datasets across all rounds.
6. Preserve completed analyses as we move through the project.
7. Combine findings later without losing the original work.

### Notebook Ownership

Each round should have a designated primary owner.

For example, Kedrian is the primary owner of the existing First Round notebook.

We can assign additional rounds as the project progresses.

Both collaborators may review and contribute to any notebook, but we should coordinate before editing the same file.

**Do not create duplicate notebooks for the same round.**

When continuing an existing analysis, open and update its original notebook rather than creating another copy.

---

# 2. Existing Shared Datasets

The repository already contains 11 CSV datasets.

### Current Dataset Inventory

| Dataset | Records |
|---|---:|
| `March_Madness_Data_Clean_Selected_Data_Points.csv` | 8,680 |
| `MNCAATourneyCompactResults.csv` | 2,585 |
| `MNCAATourneyDetailedResults.csv` | 1,449 |
| `MNCAATourneySeedRoundSlots.csv` | 776 |
| `MNCAATourneySeeds.csv` | 2,694 |
| `MNCAATourneySlots.csv` | 2,653 |
| `MRegularSeasonCompactResults.csv` | 198,577 |
| `MRegularSeasonDetailedResults.csv` | 124,529 |
| `MTeamConferences.csv` | 13,753 |
| `MTeamSpellings.csv` | 1,178 |
| `MTeams.csv` | 381 |

These files are already uploaded to GitHub and available to both collaborators.

**Do not upload additional copies of these datasets.**

All tournament-round notebooks should reuse these shared files.

### One Shared Source of Data

We want one authoritative copy of each dataset.

For example, if the Second Round analysis requires `MNCAATourneyCompactResults.csv`, it should load the existing file through the GitHub Dataset Setup code.

It should not create or upload a second version of the same CSV.

If we identify a new data source that is not already available, we can upload it once to the shared repository.

---

# 3. Getting Access to GitHub

## Step 1 — Create a GitHub Account

If you do not already have an account:

1. Visit https://github.com/signup.
2. Create a free GitHub account.
3. Verify your email address.
4. Sign in.

## Step 2 — Accept the Repository Invitation

Kedrian will invite A.J. to collaborate on the private repository.

1. Open the invitation email from GitHub.
2. Sign in to your GitHub account.
3. Accept the repository invitation.
4. Open the shared project repository.

Repository:

https://github.com/kkoger78/INSY-6500-march-madness-eda-project

Once the invitation is accepted, A.J. should be able to view the notebooks, datasets, and README.

**Important:** A.J. does not need to create another repository or duplicate the existing project.

Both collaborators will work within the same shared repository.

---

# 4. Opening GitHub Notebooks in Google Colab

Google Colab allows us to work directly with Jupyter notebooks through a web browser.

## Step 1 — Open Google Colab

Visit:

https://colab.research.google.com/

Sign in with your Google account.

## Step 2 — Open the Shared Repository

1. In Google Colab, select **File → Open notebook**.
2. Select the **GitHub** tab.
3. Enter `kkoger78` or the repository URL in the search field.
4. Check **Include private repos**.
5. Authorize GitHub access if prompted.
6. Select `kkoger78/INSY-6500-march-madness-eda-project`.
7. Select the `main` branch.
8. Choose the notebook you want to open.

For initial setup, open:

`KK_First_Round_Analysis.ipynb`

This notebook contains the working GitHub dataset setup and can be used to verify that your environment is configured correctly.

### Important

Opening a GitHub notebook in Colab does not automatically place the project's CSV datasets in the Colab runtime.

The notebook includes a separate setup cell that downloads the required datasets securely.

---

# 5. Creating a GitHub Access Token

Because our repository is private, each collaborator must authorize their own Colab runtime to download the shared datasets.

We accomplish this through a GitHub Personal Access Token (PAT).

**Each collaborator must create and use their own token.**

Do not share personal access tokens.

## Step 1 — Open Token Settings

Visit:

https://github.com/settings/tokens

GitHub supports fine-grained and classic personal access tokens.

### For the Repository Owner

A fine-grained personal access token can be used with these settings:

| Setting | Value |
|---|---|
| Token name | `March Madness Colab` |
| Resource owner | `kkoger78` |
| Repository access | Only select repositories |
| Repository | `INSY-6500-march-madness-eda-project` |
| Contents permission | Read-only |
| Expiration | Long enough to complete the project |

Generate the token and securely copy it.

### For A.J. as a Collaborator

GitHub may not allow a fine-grained token to select a private repository owned by another personal account.

If the shared repository is unavailable when creating a fine-grained token, contact Kedrian before proceeding.

A classic token using the `repo` scope is a possible alternative for a collaborator who already has repository access.

However, **classic tokens with the `repo` scope grant broader repository permissions**, so they should be handled carefully and assigned a limited expiration.

To create a classic token, when necessary:

1. Open GitHub personal access token settings.
2. Select **Tokens (classic)**.
3. Choose **Generate new token (classic)**.
4. Enter a descriptive token name.
5. Select an appropriate expiration.
6. Select the `repo` scope.
7. Generate the token.
8. Copy the token securely.

### Token Security Rules

- Never share your token with another collaborator.
- Never paste your token directly into notebook code.
- Never upload a token to GitHub.
- Never include a token in the README or other project files.
- Never share screenshots containing visible tokens.
- Revoke a token immediately if it is exposed.

Each collaborator's token is stored privately in their own Google Colab account.

---

# 6. Configuring Google Colab Secrets

Once your GitHub token has been created:

1. Return to Google Colab.
2. Open the project notebook.
3. Click the **Secrets** key icon in the left sidebar.
4. Select **Add new secret**.
5. Enter the following secret name:

   `GITHUB_TOKEN`

6. Paste your personal token into the value field.
7. Enable **Notebook access**.

The notebook retrieves your token using:

```python
from google.colab import userdata

github_token = userdata.get("GITHUB_TOKEN")
```

This allows the notebook to authenticate with GitHub without exposing your credentials in its source code.

### Important

Both Kedrian and A.J. will use the secret name `GITHUB_TOKEN`, but each person stores their own token.

The secret belongs to the individual Google Colab account, not the GitHub repository.

---

# 7. Loading Shared Datasets in Google Colab

The existing First Round notebook contains a working GitHub Dataset Setup cell.

This setup:

1. Retrieves the GitHub token from Colab Secrets.
2. Connects to the private repository.
3. Identifies CSV files in the repository's main directory.
4. Downloads the datasets into `/content`.
5. Verifies that the downloaded files contain readable data.

All 11 existing CSV datasets have been successfully downloaded and tested using this process.

### Running the Setup

1. Open the notebook in Colab.
2. Confirm that `GITHUB_TOKEN` is configured.
3. Run the GitHub Dataset Setup cell.
4. Confirm that the datasets download successfully.

### Expected Main Dataset Results

| Check | Expected |
|---|---|
| Main dataset | `March_Madness_Data_Clean_Selected_Data_Points.csv` |
| Rows | 8,680 |
| Columns | 41 |
| Total shared CSV files | 11 |
| Working directory | `/content` |

### Important: Colab Runtime Storage

Files downloaded into `/content` are temporary runtime files.

They may disappear when a runtime disconnects or restarts.

This is normal.

The original datasets remain stored in GitHub.

To restore the runtime files, rerun the GitHub Dataset Setup cell.

**Do not manually reupload the existing CSV files each time a Colab session starts.**

---

# 8. Running the First Round Notebook

Before beginning a separate analysis, A.J. should verify that the existing First Round notebook works in his Colab environment.

### Instructions

1. Open `KK_First_Round_Analysis.ipynb` from the shared GitHub repository.
2. Verify the `GITHUB_TOKEN` secret is configured and accessible.
3. Select **Runtime → Restart session and run all**.
4. Allow the notebook to execute.
5. Review the output.

The notebook should successfully complete its data loading, cleaning, exploratory analysis, and predictive modeling sections.

The main dataset should load with:

- 8,680 rows.
- 41 columns.

The notebook should download the 11 shared CSV datasets.

If all cells execute successfully, the Colab environment is ready for additional analyses.

**Do not modify the First Round notebook simply to test the environment.**

---

# 9. Creating a Notebook for a New Tournament Round

As we complete each tournament round, we will create a new Jupyter notebook.

Examples include:

- `Second_Round_Analysis.ipynb`
- `Sweet_16_Analysis.ipynb`
- `Elite_8_Analysis.ipynb`
- `Final_Four_Analysis.ipynb`
- `Championship_Analysis.ipynb`

Each notebook should focus on the statistical analysis and findings for its respective round.

## Recommended Starting Process

1. Open the existing First Round notebook in Google Colab.
2. Select **File → Save a copy in Drive** to create a separate starting notebook.
3. Rename the copy to the agreed-upon filename for the new round.
4. Retain the existing library imports.
5. Retain the working GitHub Dataset Setup code.
6. Retain the main dataset-loading code if it is applicable.
7. Remove analyses specific to the First Round that are not needed.
8. Add the research questions, cleaning steps, calculations, visualizations, and models for the new round.
9. Test the notebook.
10. Save the new notebook to the shared GitHub repository.

This approach lets us reuse the working project setup without duplicating CSV files.

### Example: Creating the Second Round Notebook

When the Second Round analysis begins, create:

`Second_Round_Analysis.ipynb`

The new notebook can reuse the existing datasets, but should contain only the analysis relevant to the Second Round.

When saved to GitHub, it should appear alongside the completed First Round notebook.

### Important

Creating a new notebook for a different tournament round is intentional and appropriate.

Creating repeated copies of the same round's notebook is not.

**One tournament round = one main analysis notebook.**

---

# 10. Saving Colab Changes Back to GitHub

We can make changes directly in Google Colab and commit the updated notebooks to GitHub.

This is the primary workflow for our project.

**Colab is where we perform the analysis. GitHub is where we preserve and share the work.**

## Updating an Existing Notebook

For example, suppose Kedrian wants to update:

`KK_First_Round_Analysis.ipynb`

### Instructions

1. Open the notebook from GitHub in Google Colab.
2. Make the necessary changes.
3. Run the updated code cells.
4. Verify the results.
5. Select **File → Save**.

For a notebook opened from GitHub, Colab may display a GitHub save dialog. If it does not, use the available GitHub save option, which may be labeled **Save a copy in GitHub**.

Confirm the following settings:

| Field | Selection |
|---|---|
| Repository | `kkoger78/INSY-6500-march-madness-eda-project` |
| Branch | `main` |
| File path | `KK_First_Round_Analysis.ipynb` |
| Commit message | Describe the update |

For example:

`Update First Round predictive model`

Then click **OK** to commit the notebook.

### Avoid Creating Duplicate Notebooks

When updating an existing notebook, use its **exact existing filename and path**.

Do not save an ordinary update under names such as:

- `KK_First_Round_Analysis_v2.ipynb`
- `Copy_of_KK_First_Round_Analysis.ipynb`
- `KK_First_Round_Analysis_Final.ipynb`
- `KK_First_Round_Analysis_Final2.ipynb`

These would create unnecessary additional notebooks.

Instead, update the existing file.

GitHub records the history of commits, so we do not need separate notebook files for every revision.

## Saving a New Notebook to GitHub

When creating a notebook for a different round:

1. Complete the initial notebook in Colab.
2. Select the GitHub save option.
3. Choose the shared repository.
4. Select the `main` branch.
5. Enter the agreed-upon new filename.

For example:

`Second_Round_Analysis.ipynb`

6. Enter a descriptive commit message.

For example:

`Add Second Round analysis notebook`

7. Leave notebook outputs excluded if the save dialog provides that option, unless outputs are required.
8. Click **OK**.

This creates the new notebook in GitHub.

It does not create duplicate datasets.

## Verifying That GitHub Updated

After saving:

1. Return to the GitHub repository.
2. Confirm that the correct notebook exists.
3. Open it.
4. Verify that the changes are present.
5. Review the latest commit message if needed.

**Important:** Changes are not continuously synchronized from Colab to GitHub.

A successful GitHub commit is what makes the updated notebook available to the other collaborator.

### Working on the Same Notebook

Two collaborators should not edit the same notebook simultaneously without coordinating.

If one person saves an older Colab version after another has committed newer changes, the newer work could be overwritten.

Before editing a shared notebook, check with the collaborator responsible for that round.

---

# 11. Uploading New Files to GitHub

We may identify additional datasets, reference files, documents, or other supporting materials during the project.

New files can be uploaded directly through GitHub.

## Uploading a New Dataset

1. Open the shared repository:

   https://github.com/kkoger78/INSY-6500-march-madness-eda-project

2. Confirm you are on the `main` branch.
3. Review the existing files to make sure the dataset is not already present.
4. Click **Add file → Upload files**.
5. Select the new file from your computer.
6. Verify its filename.
7. Enter a descriptive commit message.

For example:

`Add historical NCAA tournament statistics`

8. Commit the upload.

The new file will then be available to both collaborators.

### Reusing Existing Files

Before uploading any dataset, check whether it already exists.

| Situation | Action |
|---|---|
| Need one of the existing 11 CSV files | Reuse it |
| Need an existing file in another notebook | Reference the shared file |
| Have a genuinely new dataset | Upload it once |
| Need to update an existing dataset | Coordinate and replace/update the original |
| Need a new tournament-round notebook | Create one new `.ipynb` |
| Need to revise an existing round | Update its existing `.ipynb` |

### Avoid Duplicate CSV Files

Do not create files such as:

- `MNCAATourneySeeds_copy.csv`
- `MNCAATourneySeeds (1).csv`
- `MTeams_new.csv`
- `MTeams_updated2.csv`
- `March_Madness_Data_Final_Final.csv`

We want a single source of truth for our datasets.

### Updating an Existing Dataset

If a CSV file contains errors or needs corrections:

1. Discuss the proposed changes with the other collaborator.
2. Confirm which file needs to be modified.
3. Preserve its original filename and location where appropriate.
4. Replace or update the existing file through GitHub.
5. Commit the change with a clear explanation.
6. Rerun the notebooks affected by the update.

Do not upload a revised file under a different name unless both collaborators agree that it represents a genuinely separate dataset.

### Large Files

GitHub's website has file upload size limits.

If a new dataset is too large to upload through the browser, discuss an alternative approach rather than splitting it into unnecessary duplicate files.

The large `MMasseyOrdinals.csv` dataset is not required for our current analysis and has intentionally been excluded.

---

# 12. Uploading Files in Colab vs. GitHub

It is important to understand that Colab and GitHub do not share a live file system.

### Uploading a File Into Colab

Google Colab includes a **Files** sidebar that allows temporary file uploads.

However, uploading a CSV through Colab's Files sidebar does **not** add the file to our GitHub repository.

The file only exists in the current Colab runtime until it is saved elsewhere.

### Uploading a File Into GitHub

Uploading and committing a file through GitHub makes it available in the shared repository.

Both collaborators can then access it.

### Working With New CSV Files

If we identify a new dataset that both collaborators need:

1. Verify that it is not already in the repository.
2. Upload it to GitHub.
3. Commit the new file.
4. Rerun the GitHub Dataset Setup cell in Colab.
5. Load the dataset using its filename.

The existing setup automatically discovers CSV files in the repository's main directory.

CSV files stored in subfolders require adjustments to the setup code.

### Important Distinction

The existing GitHub Dataset Setup code **downloads** shared datasets from GitHub into Colab.

It does not automatically upload newly created CSV files from Colab back to GitHub.

For new CSV files, use GitHub's upload process or another intentional commit workflow.

---

# 13. Collaboration and Project Management

## Working Independently

Both collaborators can work simultaneously on different tournament rounds.

For example:

- Kedrian works on First Round analysis.
- A.J. works on Second Round analysis.

Each collaborator can open their assigned notebook in Google Colab, execute code, and commit changes back to the shared repository.

Both notebooks can use the same existing CSV datasets.

There is no need to copy the datasets into separate repositories or upload them again.

## Shared Responsibilities

Both collaborators should:

1. Keep assigned notebooks organized.
2. Verify calculations and model results.
3. Reuse existing datasets.
4. Communicate proposed changes to shared data.
5. Commit completed work regularly.
6. Avoid overwriting another collaborator's changes.
7. Review the findings from other tournament rounds.
8. Coordinate the final project integration.

## Commit Message Guidelines

Every significant GitHub update should include a short description.

Examples:

- `Add First Round data quality assessment`
- `Update First Round logistic regression model`
- `Create Second Round analysis notebook`
- `Add Sweet 16 statistical comparisons`
- `Fix tournament results mapping`
- `Update Championship analysis`
- `Revise project README`

Descriptive messages make it easier to understand what changed and when.

## Preventing Conflicts

When collaborating:

- Work in separate notebooks whenever possible.
- Coordinate before editing the same notebook.
- Use the existing filename when updating an existing notebook.
- Verify GitHub commits before beginning new work.
- Discuss any dataset changes that could affect other analyses.
- Do not create unnecessary duplicate files.

**GitHub is our shared project record. Colab is our working environment.**

---

# 14. Recommended Workflow for Each Tournament Round

We will follow a consistent process as we progress through the tournament.

## Step 1 — Define Research Questions

Determine what we want to understand or predict for the tournament round.

Questions may involve:

- Statistical differences between winning and losing teams.
- Offensive and defensive performance.
- Tournament seeding.
- Upset characteristics.
- Statistical factors associated with advancement.
- Predictive model performance.

The exact questions may differ by round.

## Step 2 — Create the Round Notebook

Create one `.ipynb` file for the specific tournament round.

Use the existing notebook as a setup reference where appropriate.

## Step 3 — Load Shared Data

Run the GitHub Dataset Setup cell to access the existing repository CSV files.

Add new source datasets only when necessary.

## Step 4 — Perform Data Quality Checks

Verify data dimensions, missing values, duplicates, team matching, and other relevant issues.

## Step 5 — Conduct Exploratory Analysis

Examine patterns in tournament outcomes and statistical rankings.

## Step 6 — Build and Evaluate Models

Where appropriate, evaluate predictive approaches for the specific round.

Preserve the distinction between historical statistical associations and genuinely prospective predictions.

## Step 7 — Document Findings

Include Markdown explanations of:

- Research questions.
- Data sources and methods.
- Statistical findings.
- Model results.
- Limitations.
- Conclusions.

## Step 8 — Save to GitHub

Commit the completed or updated notebook using its agreed-upon filename.

## Step 9 — Review Together

Compare the findings with earlier rounds and identify whether the results support or challenge our previous conclusions.

Repeat this process for each tournament round.

---

# 15. Combining Our Analyses at the End

Each round will remain in its own notebook throughout development.

Once the tournament analyses are complete, we can decide whether a combined notebook is beneficial.

### Option 1 — Keep Separate Notebooks

We can preserve the individual notebooks and incorporate the important findings into the final written report.

This approach keeps the code organized and the project easy to review.

### Option 2 — Create a Final Combined Notebook

If we need one executable notebook containing the major findings, we can create:

`Final_March_Madness_Analysis.ipynb`

This notebook could integrate:

1. Shared data loading and preparation.
2. First Round findings.
3. Second Round findings.
4. Sweet 16 findings.
5. Elite Eight findings.
6. Final Four findings.
7. Championship findings.
8. Overall predictive modeling.
9. Final conclusions and limitations.

### How We Should Combine the Work

We should not simply paste every cell from every notebook into one large file.

Instead, we should:

- Keep one set of imports.
- Keep one shared dataset-loading setup.
- Standardize reusable data preparation where appropriate.
- Incorporate important round-specific analyses.
- Remove redundant calculations and duplicate visualizations.
- Avoid conflicting variable names.
- Verify that the combined notebook runs successfully from a clean session.

**The original round notebooks should remain in GitHub even if we create a final combined notebook.**

This preserves our work and provides a clear record of how the analysis developed.

---

# 16. Recommended Daily Workflow

## Beginning a Work Session

1. Open the GitHub repository.
2. Identify the notebook you need.
3. Open that notebook directly in Google Colab.
4. Verify that your `GITHUB_TOKEN` secret is available.
5. Run the GitHub Dataset Setup cell.
6. Continue the analysis.

## During a Work Session

1. Write and execute Python code.
2. Review output for errors.
3. Document findings using Markdown.
4. Reuse existing datasets.
5. Avoid unnecessary duplicate files.
6. Coordinate changes that affect shared work.

## Ending a Work Session

1. Run the relevant notebook cells.
2. Verify results.
3. Save the notebook back to GitHub.
4. Confirm the repository and branch are correct.
5. Confirm the notebook filename is correct.
6. Enter a descriptive commit message.
7. Complete the commit.
8. Verify that the update appears on GitHub.

**Remember:** Changes are shared through GitHub commits, not automatically as code is typed in Colab.

---

# 17. Troubleshooting

## Cannot See the Private Repository

Verify that:

- The GitHub invitation has been accepted.
- You are signed into the correct GitHub account.
- **Include private repos** is checked in Colab.
- GitHub authorization has been completed.

## `GITHUB_TOKEN` Cannot Be Found

Open Colab Secrets and confirm:

- The secret name is exactly `GITHUB_TOKEN`.
- The token value is present.
- Notebook access is enabled.

## GitHub Returns a 401 or 403 Error

Possible causes include:

- Expired access token.
- Incorrect token permissions.
- Missing repository access.
- Incorrect GitHub account.

Review the account and token settings before retrying.

## CSV Files Are Missing

Run the GitHub Dataset Setup cell.

The datasets must be downloaded into the Colab runtime before they can be loaded with pandas.

## Main Dataset Has Incorrect Dimensions

The main cleaned dataset should contain:

- **8,680 rows**
- **41 columns**

If these values are incorrect, confirm that the correct CSV was downloaded.

## GitHub Changes Are Not Showing

Verify that:

1. The notebook was saved using Colab's GitHub save workflow.
2. The correct repository was selected.
3. The correct branch was selected.
4. The filename matches the intended notebook.
5. The commit completed successfully.

Saving only to Google Drive does not update GitHub.

## A Duplicate Notebook Appeared

Check whether the extra notebook was saved under a different filename.

Identify the version containing the intended changes before deleting or replacing anything.

Use the original notebook's exact filename for future updates.

## New Dataset Is Not Available in Colab

Verify that:

1. The dataset was committed to GitHub.
2. The CSV is stored in the repository's main directory.
3. The GitHub Dataset Setup cell has been rerun.
4. The code references the correct filename.

## Two Collaborators Modified the Same Notebook

Stop and compare the versions before committing additional changes.

Coordinate which changes should be preserved.

Avoid overwriting the repository's latest version with an older Colab session.

---

# 18. Final Project Checklist

Before submitting the project, we should verify the following:

- [ ] Each required tournament round has a completed analysis.
- [ ] Each round is saved in its own notebook.
- [ ] The notebooks use shared datasets without unnecessary duplicates.
- [ ] Both collaborators' contributions are available in GitHub.
- [ ] All required notebooks run successfully.
- [ ] Data cleaning and analytical methods are documented.
- [ ] Statistical results and visualizations have been reviewed.
- [ ] Predictive models are evaluated appropriately.
- [ ] Important assumptions and limitations are documented.
- [ ] The final report incorporates findings from the completed analyses.
- [ ] A combined notebook has been created if needed.
- [ ] The repository contains the final approved project files.

---

# 19. Quick Reference Guide

| Task | Where to Do It |
|---|---|
| View project files | GitHub |
| Open a shared notebook | Google Colab → GitHub |
| Write Python code | Google Colab |
| Run statistical analysis | Google Colab |
| Configure GitHub authentication | Google Colab Secrets |
| Access shared CSV files | Existing GitHub Dataset Setup cell |
| Create a new round notebook | Google Colab |
| Save notebook changes | Colab → GitHub commit |
| Upload a new CSV dataset | GitHub website |
| Update an existing notebook | Open existing file in Colab and commit to the same path |
| Review collaborator changes | GitHub |
| Combine round findings | Final report or optional integration notebook |
| Review project instructions | `README.md` |

## Important Links

**GitHub Repository**

https://github.com/kkoger78/INSY-6500-march-madness-eda-project

**Google Colab**

https://colab.research.google.com/

**GitHub Account Registration**

https://github.com/signup

**GitHub Personal Access Token Settings**

https://github.com/settings/tokens

---

## Final Collaboration Guidelines

Our project will use **one shared GitHub repository, one authoritative copy of each dataset, and one main Jupyter notebook per tournament round**.

We will create new notebooks as we begin additional rounds, reuse existing data whenever possible, and commit notebook changes directly from Google Colab to GitHub.

Both collaborators can work independently on different analyses while maintaining access to the same shared project files.

At the end, we will review the findings across all tournament rounds and combine the relevant work into a final report or integrated notebook if necessary.

**Our goal is an organized, reproducible, collaborative March Madness analysis without duplicated datasets, conflicting notebooks, or lost work.**
