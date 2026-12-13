# Instance schema (version 1.0)

All JSON entries in `instances/{aligned,shifted}/` share the same structure.

| Field | Meaning |
| --- | --- |
| `instance_id` | Stable ID, unique within this dataset |
| `family` | `aligned` or `shifted` |
| `problem.n`, `.m`, `.p` | Decision variables, objectives, polyhedral inequalities |
| `problem.Q` | `n x n` symmetric positive-semidefinite shared quadratic Hessian |
| `problem.C` | `m x n`, row `i` is coefficient vector `c_i` (zero-based indexing) |
| `problem.d` | `m` constant offsets `d_i` |
| `problem.A`, `.b` | `p x n` matrix and length-`p` upper bounds for `A x <= b` |
| `reference.optimal_x` | A rational optimal decision vector, not necessarily unique |
| `reference.optimal_sorted_objectives` | Descending-sorted optimal values, length `m` |
| `reference.optimal_ordered_sums` | Cumulative sums of the sorted optimal values, length `m` |
| `generation.random_seed` | Deterministic coefficient-generation seed; `seed_index` is the index in benchmark CSVs |

**Rational values:** every scalar in `Q`, `C`, `d`, `A`, `b`, and the reference arrays is a JSON string containing an integer or signed `numerator/positive_denominator`. Examples: `"-11"`, `"2/5"`. Convert these strings to exact rational numbers before computing. No implicit transposition or normalization is applied.

**Mathematical objective:** `g_i(x) = (1/2) x' Q x + C[i] x + d[i]`. Minimize the nonincreasingly sorted `m`-vector `g(x)` lexicographically on `A x <= b`.

**Timing CSVs:** `instance_id` joins the measurement to a unique instance. Each row is one execution (`repeat` differentiates repeated timings on the same instance). `*_ms` values are elapsed milliseconds in the original environment. `sharp_total_ms` is first-stage rational certification plus exactly certified post-first-stage LP processing. `qcqp_total_ms` or `baseline_total_ms` is the same first-stage rational certification plus numerical repeated-QCQP candidate generation and independent exact QCQP/KKT checking. `joint_certified=True` means both complete method pipelines were marked certified by the research implementation. Other Boolean status columns retain their literal archived meanings. `*_stage_statuses` separates individual stage outcomes. Exact certificates themselves are **not included** in the source files of this dataset, so the CSV flags are archived experimental outcomes rather than independently rechecked proof objects.

**Important distinction:** A failed ordinary KKT check is a failure of that certification route, not proof that the original QCQP optimum or a different certification algorithm fails.
