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

`{E : Type*} [NormedAddCommGroup E] (v : ℝ → E → E)`

* `E` is the type of the state; they simply use a normed additive commutative group.
  * This seems general enough to cover vector-valued states?

`(tMin t₀ tMax : ℝ)`

They consider a solution on the interval $[t_{\min}, t_{\max}]$ with $t_0 \in [t_{\min}, t_{\max}]$. So both forward and backward in time.

`ht₀ : t₀ ∈ Icc tMin tMax`

This specifies that $t_0 \in [t_{\min}, t_{\max}]$. The [`Icc` type](https://github.com/jusevitch/mathlib4/blob/13d0934bbc04883bc4edb521cbbb24920db26fb7/Mathlib/Order/Interval/Set/Basic.lean#L53-L55) represents a closed interval. They create an instance of the type called `ht0` to represent the hypothesis; i.e. they assume that it's true. The object `ht0` is stored within the structure.

`hR : 0 ≤ R`

This is their hypothesis that the radius `R` is nonnegative. I think `R` is the radius of a closed ball.

`lipschitz : ∀ t ∈ Icc tMin tMax, LipschitzOnWith L (v t) (closedBall x₀ R)`

The object `lipschitz` is their hypothesis / assumption that the function is Lipschitz. Let's break down the type of this assumption further.

* `∀ t ∈ Icc tMin tMax`: Straitforward, this states that the next proposition holds for all $t \in [t_{\min}, t_{\max}]$. Remember that `Icc` is a function mapping two points to their closed interval.

* `LipschitzOnWith`: So there is apparently an entire file called [Lipschitz.lean](https://github.com/jusevitch/mathlib4/blob/master/Mathlib/Topology/EMetricSpace/Lipschitz.lean) dealing with Lipschitz continuity. 
