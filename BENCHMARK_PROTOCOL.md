# Benchmark protocol and interpretation

## Scope

Two original experiment families are preserved:

1. `aligned_certified_timings.csv`: exact KKT reconstruction was successful for both methods in all archived runs (18/18).
2. `shifted_certified_timings.csv`: a more difficult family with nonzero rational reference optimizers; preserve all status outcomes, including conventional KKT certification failures (8/18 jointly certified in the archived experiment).

Each family contains 9 distinct instances (`n=3,4,5`, three independent seeds per size), measured twice, for 18 executions. The same instance and seed are used for each paired method execution. Success counts are **per execution**, not per distinct problem instance.

## Timing fields

Each table contains the shared initial exact first-stage certification (`first_exact_ms`) and independent method-specific later-stage computations. The proposed-method total includes its certified LP backend; the conventional total includes repeated numerical QCQP solves and independently checked rational KKT certificates for those stages. The reported totals were generated in the same research Python environment. The conventional QCQP numerical candidate generator was **SciPy SLSQP**, not a commercial solver. Numerical solutions were never accepted as exact by themselves.

Rows not jointly certified should **not** enter paired runtime speedup calculations. Keep all original attempts in success-rate statistics. The data are pilot timings with small sample sizes, dependent on the original environment.

Suggested summary: for each `n`, first report both exact-certification success counts / total attempts; among `joint_certified=True` rows, report the median method times and the **median paired ratio** (`baseline_total_ms / sharp_total_ms`). Note that ratio of medians generally differs from median of paired ratios.

## Limitations

- Dense coefficient arrays do **not** imply a full-rank Hessian: all released instances have `rank(Q)=1`.
- Objective pairs and offsets are intentionally structured, making reference optima independently knowable.
- Hardware, operating-system build, BLAS configuration and exact dependency versions were not captured in the available archived timing outputs. Do not claim complete computational reproducibility from the dataset alone.
- The general algorithmic source code, original QCQP solver harness and exact KKT reconstruction backend are **not public in this repository** and are available upon reasonable request from the corresponding author.
- Certification statuses are archival metadata, not distributed independently verifiable proof objects.
- Conventional exact KKT failure does not establish mathematical failure of conventional QCQP pre-emption.

## Public comparison policy

Use the benchmark instances with any independent implementation. If publishing new timing results, disclose solver version, hardware, threads, feasibility tolerances, reconstruction policy, exact certificate method, warm-starts and failure handling. Do not identify these historical SLSQP results as Gurobi/MOSEK performance.
