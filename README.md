# amip-robustness-jax
Unofficial JAX reproduction of 'An Automatic Finite-Sample Robustness Metric: When Can Dropping a Little Data Make a Big Difference?' (Tamara et al.), evaluating robustness of statistical methods under small data removal.

## Cash transfers (Section 4.2)

Run [`notebooks/cash_transfers.ipynb`](notebooks/cash_transfers.ipynb) from the
repository root or the `notebooks/` directory. The notebook contains the complete
data export and JAX analysis, following the staged structure of
`notebooks/microcredit.ipynb`.

Requirements: R with the `foreign` package and `Rscript` on PATH; Python with JAX,
NumPy, pandas, Patsy, SciPy, and IPython.

- Extract the [original data archive](https://www.openicpsr.org/openicpsr/project/113289/version/V1/view)
  so the raw input is at `data/113289-V1-2/table1.dta`.
- The embedded `r_export` reads that Stata file and regenerates
  `data/cash_transfers/processed_CT_data.csv` on each run. The temporary R script
  is executed with `subprocess.run`; no separate cash-transfer R scripts or
  previously processed CSV/RDS files are required.
- The downloaded source archive is left intact. Generated cash-transfer data is
  ignored by Git. The remaining `data/data_processing/prepare_OHIE_data.R` is for
  Oregon and is unrelated to this workflow.
- Run all cells to check the six sample sizes, coefficient/standard-error
  derivatives, and all 18 published AMIP deletion counts and refits in Table 3.
