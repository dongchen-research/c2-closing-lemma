# A counterexample to the C² closing lemma

Dong Chen  
Indiana University Indianapolis

This repository contains the manuscript and Lean formalization
of a counterexample to the C² closing lemma for diffeomorphisms.

## Manuscript

[Current manuscript (PDF)](closing_lemma_28_journal_v3.pdf)

## Lean formalization

[Complete Lean project](C2_Closing_JournalV3_Lean.zip)

The formalization includes Theorem 1.1, Corollary 1.2,
Lemma 6.2 and Proposition 6.6.

The verification was completed using Lean 4.37.1 and Mathlib.

- 525 modules
- 15,597 logical declarations
- Successful kernel replay
- No sorry or native_decide
- Only the three standard axioms: propext, Classical.choice
  and Quot.sound

The archive includes the source files, verification scripts,
dependency information and verification logs.

## Reproducing the verification

Extract the complete Lean project and run the following
commands in the project directory.

    lake exe cache get
    sh verify.sh

## Version history

- December 28, 2026. Earlier manuscript and Lean formalization.
- December 29, 2026. Revised manuscript and strengthened
  Lean formalization, including the Lyapunov exponent
  multiplicities and the equivalence of the C² topologies.
