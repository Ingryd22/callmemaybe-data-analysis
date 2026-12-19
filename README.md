# CallMeMaybe | Contact Center Performance Analysis

**Author:** Ingryd Oliveira · TripleTen Data Analyst bootcamp (educational project)

## Business objective
Assess operational performance and identify operators who may need investigation.

## Methodology
Cleaned and integrated telephony records, built weighted KPIs, defined activity-specific quartile thresholds, and applied nonparametric hypothesis tests.

## Key findings
Evaluated 766 of 1,092 operators; flagged 315 with at least one signal, including 68 with multiple signals. These flags support investigation rather than individual performance judgments.

## Technologies
pandas, numpy, matplotlib, seaborn, scipy.

## Project files
- `analysis.ipynb`: original analysis, with reviewer feedback removed and local data paths adapted.
- `requirements.txt`: required Python packages (versions not pinned).

## Data and reproducibility
The original TripleTen datasets were not present in the recovered files. To reproduce the analysis, place the following files in a `data/` directory next to the notebook:

- `telecom_dataset_us.csv`
- `telecom_clients_us.csv`

## How to run
From this repository's directory, create and activate a Python virtual environment, then run:

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The saved results are from the educational notebook; this portfolio copy has not been rerun against the original data.

## Contributions
Suggestions and feedback are welcome via repository issues.

## Supporting materials
- `project-plan.ipynb`: initial project decomposition.
- `executive-report.pdf`: executive presentation.
- [Tableau dashboard](https://public.tableau.com/app/profile/ingryd.oliveira6416/viz/CallMeMaybe-Final/01Visogeral?publish=yes). The dashboard uses the original operational data; totals are not directly comparable to the consolidated operator classification.
