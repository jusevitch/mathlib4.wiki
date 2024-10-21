This page analyzes the source code for [PicardLindelof.lean](https://github.com/jusevitch/mathlib4/blob/master/Mathlib/Analysis/ODE/PicardLindelof.lean).

## Structures

### IsPicardLindelof

([source](https://github.com/jusevitch/mathlib4/blob/13d0934bbc04883bc4edb521cbbb24920db26fb7/Mathlib/Analysis/ODE/PicardLindelof.lean#L48-L55))

```lean
structure IsPicardLindelof {E : Type*} [NormedAddCommGroup E] (v : ℝ → E → E) (tMin t₀ tMax : ℝ)
    (x₀ : E) (L : ℝ≥0) (R C : ℝ) : Prop where
  ht₀ : t₀ ∈ Icc tMin tMax
  hR : 0 ≤ R
  lipschitz : ∀ t ∈ Icc tMin tMax, LipschitzOnWith L (v t) (closedBall x₀ R)
  cont : ∀ x ∈ closedBall x₀ R, ContinuousOn (fun t : ℝ => v t x) (Icc tMin tMax)
  norm_le : ∀ t ∈ Icc tMin tMax, ∀ x ∈ closedBall x₀ R, ‖v t x‖ ≤ C
  C_mul_le_R : (C : ℝ) * max (tMax - t₀) (t₀ - tMin) ≤ R
```

Notes:

* `E` is the type of the state; they simply use a normed additive commutative group.
  * This seems general enough to cover vector-valued states?
* 