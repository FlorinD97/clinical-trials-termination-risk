# Round 4 - Early Trial Termination Risk

Prototype data product that estimates the probability that an interventional clinical trial will end with status `TERMINATED` instead of `COMPLETED`.

The prototype uses data from ClinicalTrials.gov, SAP HANA, and SAP HANA Predictive Analysis Library (PAL). It is designed as an early decision-support signal for sponsors, CROs, funders, and trial planners.

## Project Notebook

- [Round4_termination_risk.ipynb](./Round4_termination_risk.ipynb)

The notebook covers data download and preparation, SQL exploration, HANA model training, test-set evaluation, risk ranking, feature attributions, and scoring of two example planned trials.

## Problem

Trial termination consumes already committed resources and leaves the research question unanswered. In the analyzed dataset, the most common stopping reason was insufficient patient enrolment.

This prototype estimates termination risk before a trial starts. The model uses only registry fields that describe the planned trial design, not future outcomes or post-start recruitment progress.

## Data

- Source: [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/about-api)
- Scope: interventional trials
- Status: `COMPLETED` or `TERMINATED`
- Start date: 2008-01-01 to 2019-12-31
- Rows: 162,630
- Terminated trials: approximately 11%
- Features: 14
- Train/test split: 80% / 20%, stratified by termination status

The 2008 lower bound is used because registration became more complete around that period. The 2019 upper bound reduces survivorship bias from trials that started too recently to have a mature outcome.

## Model

The notebook trains and compares two SAP HANA PAL classifiers:

| Model | Test ROC AUC |
|---|---:|
| Logistic Regression | 0.681 |
| Hybrid Gradient Boosting | 0.715 |

The Hybrid Gradient Boosting model performed better and was selected for the prototype.

### Features

Categorical features:

- Disease area
- Trial phase
- Sponsor class
- Allocation
- Masking
- Intervention type

Numeric features:

- Number of arms
- Number of sites
- Data Monitoring Committee
- Number of secondary outcomes
- Follow-up duration
- Minimum age
- Healthy-volunteer status
- Eligibility-criteria text length

Missing follow-up duration is encoded as `-1`; missing minimum age is encoded as `0`.

## Results

| Metric | Result |
|---|---:|
| Low-risk decile: stopped early | 1.8% |
| High-risk decile: stopped early | 27.5% |
| 0.15 risk cutoff: trials flagged | 28% |
| 0.15 cutoff: recall | 54% |
| 0.15 cutoff: precision | 22% |

The cutoff of `0.15` is used instead of `0.50` because the positive class represents only about 11% of the dataset.

The most important features in the final model were eligibility-criteria length, healthy-volunteer status, disease area, follow-up duration, and intervention type.

### Example planned-trial scores

| Example | Predicted risk | Prototype flag |
|---|---:|---|
| Academic oncology trial, 1 site, 104-week follow-up | 0.32 | HIGH RISK |
| Healthy-volunteer Phase 1 trial, 1 site, 4-week follow-up | 0.03 | low risk |

The oncology trial was raised mainly by disease area, follow-up duration, and intervention type. The healthy-volunteer trial was reduced mainly by healthy-volunteer status, disease area, and sponsor class.

## Data Quality and Limitations

- Insufficient patient enrolment was the reported reason for 39% of stopped trials.
- Cancer/oncology trials had the highest observed termination rate (21%).
- Healthy-volunteer trials had the lowest observed termination rate (4%).
- 48% of records had no phase.
- 23% could not be assigned to the 13 disease-area categories.
- 23% had no parseable follow-up duration.
- 9% of terminated trials had no stopping reason.
- Stopping reasons were free text and were grouped with keyword matching.
- The termination classes are unbalanced: only about 11% of trials stopped early.

The AUC of `0.715` is suitable for ranking but not for definitive predictions. At the selected cutoff, around four out of five flagged trials still completed. The model should therefore act as a first screening signal, not an approval or compliance decision.

The model shows associations, not causality. Number of sites may reflect the final registry record rather than the originally planned design.

## Setup

### Requirements

- Python 3.9 or later
- SAP HANA Cloud trial instance with PAL enabled
- `pip`

Install dependencies:

```powershell
pip install -r requirements.txt
```

Create `.env` in the project root:

```text
HANA_HOST=your-hana-host
HANA_PORT=443
HANA_USER=your-hana-user
HANA_PASSWORD=your-hana-password
```

Do not commit `.env`.

Verify the SAP HANA connection:

```powershell
python verify_connection.py
```

Open [Round4_termination_risk.ipynb](./Round4_termination_risk.ipynb) in Jupyter or VS Code and run the cells in order.

## Repository Files

```text
Round4_termination_risk.ipynb  # End-to-end prototype
README_round_4.md              # Round 4 documentation
verify_connection.py           # HANA/PAL environment check
requirements.txt               # Python dependencies
.env                           # Local credentials, not committed
```

## Possible Next Steps

- Build a separate model for stopping-reason categories.
- Add historical recruitment-pace data.
- Score recruiting trials through time-varying features.
- Use temporal validation instead of a random split.
- Calibrate probabilities and tune the cutoff for a chosen review capacity.
