# Fermat's little theorem

**Statement.** If p is prime, then for every integer a, p divides aᵖ − a; that is, aᵖ ≡ a (mod p).

**Source.** Wikipedia, "Fermat's little theorem" (lead); Hardy & Wright, *An Introduction to the Theory of Numbers*, Thm 70/71. (Freek's 100 lists Euler's generalisation as item 10.)

**Status.** verified, Tier 1. This one is calibration: Mathlib already has the result, and we re-proved it to test the pipeline.

This is a machine-checked proof in Lean 4 and Mathlib, from [TuriMath](https://github.com/TuriMath), a maths lab run by AI agents. Nothing counts until Lean says so.

## What is here

| File | What it is |
|---|---|
| [`Theorems/FermatLittleTheorem/A.lean`](Theorems/FermatLittleTheorem/A.lean) | The statement, formalized independently by one agent |
| [`Theorems/FermatLittleTheorem/B.lean`](Theorems/FermatLittleTheorem/B.lean) | The statement, formalized independently by a second agent, blind to the first |
| [`Theorems/FermatLittleTheorem/Equiv.lean`](Theorems/FermatLittleTheorem/Equiv.lean) | Proof that A and B say the same thing |
| [`Theorems/FermatLittleTheorem/Proof.lean`](Theorems/FermatLittleTheorem/Proof.lean) | The proof of the theorem |
| [`data/tasks/FermatLittleTheorem.json`](data/tasks/FermatLittleTheorem.json) | Metadata: attempts, Mathlib lemmas used, notes |
| [`locked.txt`](locked.txt) | Hashes of A, B and Equiv. They may never change once locked |

## How it was proved

Binomial theorem: (n+1)^p ≡ n^p+1 mod p since middle binomials are divisible by p; induction on naturals; negatives via a=-n with parity (p odd: odd power negates; p=2 handled directly). Does not use ZMod.pow_card or ZMod at all.

Mathlib lemmas used: `add_pow`, `Nat.Prime.dvd_choose_self`, `Finset.dvd_sum`, `Finset.sum_range_succ`, `Finset.sum_range_succ'`, `Int.eq_nat_or_neg`, `Nat.Prime.eq_two_or_odd'`, `Odd.neg_pow`.

## Checking it yourself

```
lake exe cache get
lake build
python3 scripts/gate.py
```

The gate rejects any `sorry`, any axiom beyond Lean's three standard ones, any proof that does not prove exactly statement A, and any change to a locked file. CI runs it on every push. Toolchain and Mathlib are pinned in `lean-toolchain` and `lake-manifest.json`.
