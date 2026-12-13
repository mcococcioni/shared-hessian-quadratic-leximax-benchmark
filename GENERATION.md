# Generation and reference-solution construction

These are **structured dense rank-one-Hessian families**, not arbitrary random dense PSD matrices. Matrix entries are typically nonzero, but `rank(Q)=1` in every released instance. The affine coefficient matrix is constructed to be full rank. This limitation matters when interpreting performance.

For `n=3,4,5` and seed indices `s=0,1,2`, compute Python's `random.Random(700+s+100*n)`. Draw rows of an `n x n` integer matrix `V` independently and uniformly from `{-3,-2,-1,1,2,3}`. Reject singular matrices and redraw the whole matrix until `det(V) != 0`. Let `v_h` be row `h` of `V`, and `a=v_0`.

Use the common Hessian `Q=2 a^T a` (equivalently `Q[i,j]=2 a[i] a[j]`). For each `h=0,...,n-1`, include a pair of objectives with affine coefficients `+v_h` and `-v_h`. Initially both offsets are `4(n-h)`. For each row `v_h`, include the inequalities `v_h x <= 8n` and `-v_h x <= 8n`. The feasible set is a bounded rational parallelepiped, since `V` is invertible.

The **aligned** family uses these offsets unchanged. The **shifted** family changes the offsets of each pair `h>0` to `4(n-h)+1` and `4(n-h)-1`, respectively; the first pair is unchanged.

## Exact reference optimizer

In the aligned family, `x_star=0`. In the shifted family, solve the exact rational system `V x_star = (0,-1,...,-1)^T`. Both cases satisfy all `A x<=b` because `|v_h x_star|<=1` and `8n>=24`.

Write `q(x)=(a x)^2`. The paired costs have the form

`g_(h,+)(x) = q(x) + v_h x + D_(h,+)` and
`g_(h,-)(x) = q(x) - v_h x + D_(h,-)`.

Their maximum is `q(x) + 4(n-h) + |v_h x + delta_h|`, where `delta_0=0` and `delta_h=0` (aligned) or `1` (shifted) for `h>0`. Thus each pair's maximum is at least `4(n-h)` for every `x`. The first pair forces `a x=0` at its optimal level. Subsequent pairs attain their minimum together at `x_star`, with both values of pair `h` equal to `4(n-h)`.

Because pair levels `4n,4(n-1),...,4` differ by four, consecutive lexicographic priorities freeze each pair at its corresponding minimum. An induction over pairs gives the globally optimal descending-sorted vector

`[4n,4n,4(n-1),4(n-1),...,4,4]`.

The JSON `reference` arrays encode this vector and one attaining rational `x_star` exactly. This argument provides an independently checkable **family-specific proof**; it is not a general-purpose leximax certificate procedure.

## Notes on reproducibility

This document is a construction specification, **not a released generator implementation**. Different RNG libraries/versions or different singular-matrix rejection semantics can produce different matrices. The authoritative benchmark consists of the published JSON files. Use `instances/index.csv` to locate them.
