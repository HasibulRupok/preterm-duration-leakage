# Duration leakage in preterm birth models

Models that predict preterm birth from US birth certificates often use the total number of prenatal visits and the total weight gain. Both totals are recorded at delivery, so a shorter pregnancy has smaller values simply because it was shorter. The model is partly told the answer.

This repository has two tests for that problem, run on CDC birth records from 2023 and 2024:

- **Duration-placebo test.** Each woman keeps her own pregnancy length but gets the visit and weight-gain behaviour of randomly drawn term births. The share of the AUROC gain that survives is the duration-attributable fraction (DAF).
- **Freeze test.** The totals are scaled back to their expected values at week 24 (or 28), and the same fitted model and conformal thresholds are applied again.

![AUROC gain from real and placebo counters](Results/QPAIN2027_results_empirical/figures/Fig2_real_vs_placebo_3schedules.png)

## Main results

LightGBM, trained on 600,000 births from 2023 and tested on 500,000 from 2024, for prediction at week 24. "Counters" are the visit and weight-gain totals.

| Model and input | AUROC | Coverage, term | Coverage, preterm | Flagged preterm |
|---|---|---|---|---|
| Without counters | 0.668 | 0.900 | 0.900 | 11.7% |
| With counters, as recorded | 0.773 | 0.900 | 0.897 | 12.7% |
| With counters, frozen at week 24 | 0.583 | 0.201 | 0.993 | 80.3% |

Conformal coverage has a 90% target. The frozen row uses the visit schedule estimated from the data.

The DAF depends on the visit schedule assumed, because birth certificates carry no visit dates:

| Setting | Linear | ACOG | Data-driven |
|---|---|---|---|
| LightGBM, week 24 | 0.84 | 1.60 | 0.81 |
| Logistic regression, week 24 | 0.96 | 1.83 | 0.92 |
| LightGBM, week 28 | 0.82 | 1.60 | 0.78 |

Pregnancy length alone reproduces at least 78% of the gain under every schedule. The data-driven schedule was added after the first two disagreed, so treat it as a sensitivity analysis.

## Repository layout

```
Code/
  QPAIN2027_Preterm_Audit_Colab.ipynb        main analysis and simulation
  QPAIN2027_Empirical_Schedule_Colab.ipynb   adds the data-driven visit schedule
Results/
  QPAIN2027_results/             output of the first notebook
  QPAIN2027_results_empirical/   output of the second notebook
```

Each results folder has a plain-text summary, tables (CSV and LaTeX) and figures (PDF and PNG).

## Running the notebooks

The notebooks were written for Google Colab. A CPU runtime is enough.

1. Open a notebook in Colab.
2. Set `USE_DRIVE = False` in the first code cell if you do not want results saved to Google Drive.
3. Choose **Runtime > Run all**.

The notebooks run independently. Each one downloads the two CDC files (about 230 MB each) and checks the record counts and preterm rate before starting. The saved runs spent about 20 to 25 minutes on the main experiments, plus time for downloading and reading the data.

`QUICK_TEST = True` gives a fast trial on small samples. Do not report numbers from it.

The saved results used Python 3.13, LightGBM 4.6.0, scikit-learn 1.6.1 and pandas 2.2.3 with seed 0. The notebooks also need NumPy, SciPy, Matplotlib and pyarrow, and the `wget` and `unzip` commands.

## Data

The data are the [NCHS natality public use files](https://www.cdc.gov/nchs/data_access/VitalStatsOnline.htm) for 2023 and 2024. They are not included here. Anyone who downloads them must follow the [NCHS data use agreement](https://www.cdc.gov/nchs/data_access/restrictions.htm): use them for statistics only and do not try to identify anyone.

The cohort is singleton births at 24 weeks or later, 3,482,852 in 2023 and 3,515,502 in 2024.

## Limitations

- Visit schedules and week-24 values are estimates, since the files hold only totals.
- The files cover live births only, and spontaneous and medically indicated preterm births are not separated.
- This is a study of evaluation methods. None of the models is meant for clinical use.

## License

The code is released under the [MIT License](LICENSE). The CDC data have their own terms, linked above.
