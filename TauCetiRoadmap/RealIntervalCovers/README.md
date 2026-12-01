# Roadmap: real interval covers for Lebesgue outer measure

**Summary.** This roadmap makes Lebesgue outer measure on the real line usable through
explicit interval covers. For any subset of the real line, its outer measure is the
infimum of the total lengths of countable covers by bounded open intervals. A compact
set admits a finite cover with total length below every strict upper bound on its
measure. In the opposite direction, the length sum of any finite open interval
cover of a closed bounded interval bounds the length of that interval from above.

The development builds on the measure and compactness APIs of Mathlib. It gives
[StochasticCalculus](../StochasticCalculus/README.md) estimates for covers of real
sets, and [GeometricMeasureTheory](../GeometricMeasureTheory/README.md) a real-line
case where cover bounds and the ambient volume can be used interchangeably. Layer 1
gives the countable covering formula and two-sided estimates. Layer 2 extracts
finite covers without increasing their length budget.

## Conventions

Sets are subsets of `ℝ`, intervals are `Set.Ioo a b` with real endpoints, and their
cost is `ENNReal.ofReal (b - a)`. The case `b ≤ a` gives the empty interval at cost
zero, so a finite family can be padded to a sequence. Countable families are
indexed by `ℕ` and use `tsum`. Finite subcovers use a `Finset` of the original
indices and a finite sum. Covers can overlap. Use `MeasureTheory.volume` on all sets
and state the main formulas in `ℝ≥0∞`. The formulas serve arbitrary sets, including
sets for which no measurability hypothesis is given.

Place the resulting Lebesgue measure API alongside other real volume results,
under `TauCeti/MeasureTheory/Measure/Lebesgue/` in namespace `TauCeti`. The signatures
below use Mathlib's sets, measure, and compactness predicates directly.

## Layer 1: countable open interval covers

### 1.1 Bound from a countable cover

Let `S ⊆ ⋃ n, Set.Ioo (a n) (b n)` for `a b : ℕ → ℝ`. Prove
`volume S ≤ ∑' n, ENNReal.ofReal (b n - a n)`. This applies to overlapping
covers and to covers with infinite total cost.

*Needs:* Mathlib `MeasureTheory.measure_mono`, `MeasureTheory.measure_iUnion_le`,
and `Real.volume_Ioo`.

### 1.2 Interval-cover approximation and infimum formula

For `B : ℝ≥0∞` with `volume S < B`, produce a sequence of bounded open intervals
covering `S` whose total cost is strictly less than `B`. Combine this approximation
with §1.1 to identify `volume S` with the infimum of cover costs.

*Route.* Use the identity Stieltjes measure and the countable set-cover formula
for its outer measure. From a cover with cost below `B`, choose bounded half-open
intervals by approximating the length infimum for each set, then enlarge them to
bounded open intervals. Allocate positive summable errors below the available
slack. When `B = ∞`, choose a finite intermediate bound.

*Needs:* §1.1; Mathlib `Real.volume_eq_stieltjes_id`, `StieltjesFunction.length_eq`,
and `MeasureTheory.OuterMeasure.ofFunction_apply`.

The following Lean signature illustrates the equality.

```lean
theorem volume_eq_iInf_openIntervalCover (S : Set ℝ) :
    volume S =
      ⨅ (a : ℕ → ℝ) (b : ℕ → ℝ) (_ : S ⊆ ⋃ n, Set.Ioo (a n) (b n)),
        ∑' n, ENNReal.ofReal (b n - a n)
```

## Layer 2: finite interval covers of compact sets

### 2.1 Extract a finite subcover without increasing cost

Given a countable cover by bounded open intervals of a compact `K`, obtain a
finite subcover indexed by a finset of the original indices, with total cost at
most that of the sequence. Compare the finite sum with the full nonnegative sum.

*Needs:* Mathlib `IsCompact.elim_finite_subcover`, `isOpen_Ioo`, and finite-sum
comparison with a nonnegative `tsum`.

### 2.2 Finite covers below a strict volume bound

For `B : ℝ≥0∞` with `volume K < B` and `K` compact, obtain `m : ℕ` and endpoints
`a b : Fin m → ℝ` such that `K ⊆ ⋃ i, Set.Ioo (a i) (b i)` and
`∑ i, ENNReal.ofReal (b i - a i) < B`. Extract the finite subcover from
the approximating countable cover and reindex it.

*Needs:* §1.2 and §2.1.

### 2.3 Lower bound for finite covers of a closed interval

For `a ≤ b`, any finite family of bounded open intervals covering `Set.Icc a b`
has total cost at least `ENNReal.ofReal (b - a)`. State the estimate in terms of
the family's endpoints and its cover hypothesis. Pad the finite family with empty
intervals to apply the countable cover bound.

*Needs:* §1.1 and Mathlib `Real.volume_Icc`.

## Worked examples

- For the empty set, take all intervals empty. For the whole line, use
  `Real.volume_univ` and the cover upper bound to conclude that every covering
  sequence has infinite total cost.
- For a singleton and every `ε > 0` in `ℝ`, one bounded open interval of length less
  than `ε` suffices. A sequence of empty intervals has cost zero and fails to
  cover the singleton.
- For `a < b`, the infimum of finite-cover costs for `Set.Icc a b` is exactly
  `ENNReal.ofReal (b - a)`. The lower bound is §2.3, and a single interval with
  both endpoints enlarged gives the approximating upper bound.

## Scope and ownership

This roadmap owns countable and finite open-interval **cover estimates for
native real Lebesgue measure**, including the comparison with the interval-cover
infimum. Mathlib supplies the ambient measure, outer-measure operations,
closed-interval compactness and interval volumes. The
[StochasticCalculus worked examples](../StochasticCalculus/README.md#worked-examples)
own the half-open finite-union ring and premeasure construction. The
[GeometricMeasureTheory roadmap](../GeometricMeasureTheory/README.md) owns
geometric density, perimeter and Hausdorff measure topics.

## Exact supplier contracts

### From Mathlib measure theory

- [Real Lebesgue measure][lebesgue] supplies `Real.volume_eq_stieltjes_id`,
  `Real.volume_Ioo`, `Real.volume_Icc` and `Real.volume_univ`.
- [Stieltjes measures][stieltjes] supply `StieltjesFunction.length_eq` and the
  measure with underlying outer measure `StieltjesFunction.outer`.
  [Outer measures from set functions][of-function] supply
  `MeasureTheory.OuterMeasure.ofFunction_apply`, the infimum over sequences of
  sets covering the input. The native outer-measure API supplies
  `measure_mono` and `measure_iUnion_le`.

### From Mathlib topology

- [Compactness][compact] supplies `IsCompact.elim_finite_subcover`: from an
  open family covering a compact set it produces a finset of the original
  indices. Use `isOpen_Ioo` for each member of the family.

## References

The Mathlib source links below fix the vocabulary and the supplier statements.

[lebesgue]: https://github.com/leanprover-community/mathlib4/blob/1b1ccf4b088b32fa3f23f2de1127433254a81e1e/Mathlib/MeasureTheory/Measure/Lebesgue/Basic.lean
[stieltjes]: https://github.com/leanprover-community/mathlib4/blob/1b1ccf4b088b32fa3f23f2de1127433254a81e1e/Mathlib/MeasureTheory/Measure/Stieltjes.lean
[of-function]: https://github.com/leanprover-community/mathlib4/blob/1b1ccf4b088b32fa3f23f2de1127433254a81e1e/Mathlib/MeasureTheory/OuterMeasure/OfFunction.lean
[compact]: https://github.com/leanprover-community/mathlib4/blob/1b1ccf4b088b32fa3f23f2de1127433254a81e1e/Mathlib/Topology/Compactness/Compact.lean
