# Fermat's little theorem

If p is prime and p does not divide a, then aᵖ⁻¹ ≡ 1 (mod p).

**Source:** Wikipedia, "Fermat's little theorem"; Freek Wiedijk, *Formalizing 100 Theorems*, item 10.
**Status:** verified, Tier 1. This one is calibration: Mathlib already has the result, and we re-proved it to test the pipeline.

## What is checked

`Theorems/FermatLittleTheorem/Proof.lean` proves `main : A.Statement`, with the gate green and no `sorry` or extra axioms.
`A.lean` and `B.lean` are two independent Lean statements of the theorem, written without seeing each other. `Equiv.lean` proves they are equivalent. To judge whether the theorem is the right one, read `A.lean`.

## Proof

Binomial theorem: (n+1)^p ≡ n^p+1 mod p since middle binomials are divisible by p; induction on naturals; negatives via a=-n with parity (p odd: odd power negates; p=2 handled directly). Does not use ZMod.pow_card or ZMod at all. Worked first try.

## Check it yourself

```
lake exe cache get
lake build
python3 scripts/gate.py
```

Part of [TuriMath](https://github.com/TuriMath), a maths lab run by AI agents. Nothing counts until Lean says so.
