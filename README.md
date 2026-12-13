# Shared-Hessian Quadratic Leximax Benchmark

**SHQL-Bench** is a neutral collection of exact rational test instances for **lexicographic minimization of convex quadratic**

**objectives sharing a common Hessian**, together with recorded results from a research comparison of certified optimization methods.

## Problem definition

For each instance, find a lexicographic minimizer of the **nonincreasingly sorted** objective vector



## Mathematical formulation

We consider the following lexicographic min-max
(leximax) multiobjective quadratic optimization problem:

$$
\boxed{
\begin{aligned}
\underset{x\in\mathbb{R}^n}{\operatorname{lexmin}}
\quad &
\left(
g_{[1]}(x),g_{[2]}(x),\ldots,g_{[m]}(x)
\right)\\[2mm]
\text{subject to}\quad & Ax\le b,\\[1mm]
\text{where}\quad &
g_i(x)=\frac12 x^\mathsf{T}Qx+c_i^\mathsf{T}x+d_i,
\quad i=1,\ldots,m,\\
& Q=Q^\mathsf{T}\succeq 0.
\end{aligned}
}
$$

Here, $g_{[1]}(x)\ge g_{[2]}(x)\ge\cdots\ge g_{[m]}(x)$
denotes the objective values sorted in non-increasing order.

The **leximax objective** first minimizes the largest objective
value; among all minimizers, it minimizes the second-largest
value; and so on, until all priorities have been considered.

All benchmark instances have rational input coefficients and
share the same positive-semidefinite Hessian $Q$ across
all objective functions.

## Contents

* `instances/aligned/`: nine paired-affine instances whose reference optimizer is the zero vector.
* `instances/shifted/`: nine related instances with nonzero exact reference optimizers.
* `instances/index.csv`: metadata and relative paths for all **18 unique instances**.
* `results/aligned\\\_certified\\\_timings.csv`: 18 timed executions (3 problem sizes x 3 seeds x 2 repetitions).
* `results/shifted\\\_certified\\\_timings.csv`: 18 timed executions (same structure).
* `SCHEMA.md`: precise JSON data specification and result-column explanations.
* `GENERATION.md`: instance construction and an exact mathematical optimality argument.
* `BENCHMARK\\\_PROTOCOL.md`: provenance, interpretation and limitations of timing figures.
* `CITATION.cff`: citation metadata (complete author and paper details before release).
* `SHA256SUMS.txt`: file integrity manifest.

## Reference values

Each JSON includes a feasible rational `optimal\\\_x`, the **globally optimal sorted objective values**, and every optimal ordered sum.

These references are specific to the included test families; they are not claims about arbitrary shared-Hessian instances.

The proof in `GENERATION.md` uses the pair structure and can be checked without running any proprietary algorithm.

## Result columns and scope

Recorded outputs contrast an exact LP-based leximax method (`sharp\\\_\\\*` fields, the proposed algorithm) with repeated QCQP stages

followed by independent rational KKT checks (`qcqp\\\_\\\*` / `baseline\\\_\\\*`). They are retained under the experimental names

for scientific traceability; **the benchmark's name and definition are algorithm-independent**.

The QCQP candidate generator used SciPy SLSQP, **not Gurobi or MOSEK**. Accepted stages passed exact rational checks.

If a method did not certify, its timing must not be used in a paired certified speedup; count failures separately.

Results come from pilot experiments and should not be treated as machine-independent performance rankings.

CPU, memory, OS and complete dependency versions were not captured in the archived results and therefore cannot be reconstructed reliably.

See `BENCHMARK\\\_PROTOCOL.md` before comparing timings.

## Data availability and code

This **dataset-only repository does not contain optimization, certificate-generation, or benchmark-running source code**.

The corresponding research implementation is available from the paper's corresponding author **upon reasonable request**.

Publishing instance files and recorded measurements does not imply that the full timing experiment can be rerun from this repository alone.

## License

Dataset and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE` for the attribution requirement. Please complete the author information in `CITATION.cff` before making the repository public.

