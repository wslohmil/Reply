# Claimed flaws in the counterexamples of Picozzi (2026)

A short reference note. It summarizes the claims made by Lohmiller & Slotine about the counterexamples in Picozzi's comment on their quantum-waves paper.

> **Note:** The flaws listed here are claims made by the authors of the Reply. They are not independently verified.

## Background

| Role | Reference |
|---|---|
| Commenting paper | D. Picozzi, *A Comment on "On computing quantum waves exactly from classical action" (2026) by Lohmiller and Slotine*, Proc. R. Soc. A 482(2352): 20260420. https://doi.org/10.1098/rspa.2026.0420 |
| Paper commented on | W. Lohmiller & J.-J. Slotine, Proc. R. Soc. A 482: 20250413 (2026). https://doi.org/10.1098/rspa.2025.0413 |
| Source of the claims | Lohmiller & Slotine, *Reply to "Comment on Computing quantum waves exactly from classical action"*, arXiv:2401.03464v3 (24 Dec 2026). https://arxiv.org/abs/2401.03464 |

## What the Reply concedes

- **Section 2 (Madelung-Bohm residual):** This is consistent with the authors' Correction (Proc. R. Soc. A 483:20260669). Lemma 3.1 relies on a harmonic propagated square-root density, which was not properly highlighted.
- **Section 3 (examples):** All original examples satisfy the harmonicity condition and are correct.

## Claimed flaws in the Section 4 counterexample

1. It specifies both an initial position and an initial momentum (below eq. 4.1). Lemma 3.1 allows one or the other, not both.
2. It gives no explicit action S(x, t, x0 XOR p0) in eq. 4.6, as Lemma 3.1 requires.
3. It gives no domain of definition beyond the starting point and time where the Schrödinger equation is fulfilled.
4. Even if these were fixed, it would not counter the Correction, because density harmonicity or time-scaling is not discussed. The Reply also cites "some internal inconsistencies".

## Claimed flaw in the Section 5 counterexample

- It addresses Theorem 3 and the 2D quartic example of v1 of *Exact computation of quantum wave functions for nonlinear potentials*. These are outside the original paper, the Correction and the discussion.
- The Reply does not dispute the derivation (5.2)-(5.6) for 2→2 holomorphic maps, or the 1→1 case.
- The time-scaling construction uses harmonic N×M maps with M ≥ N. A general eikonal equation needs M > N (for example, the Kustaanheimo-Stiefel map for hydrogen, N=3, M=4). The Comment omits M > N, so the Reply calls its claim that no such transformation exists incorrect. It says the same of the related parts of the Comment's abstract and introduction.
- The current version of the nonlinear-potentials paper removes the need for density harmonicity or time-scaling. It uses a classical viscous Hamiltonian continuum instead. Reference: W. Lohmiller & J.-J. Slotine, *Exact computation of quantum wave functions for nonlinear potentials*, 2026, arXiv:2609.14480. https://doi.org/10.48550/arXiv.2609.14480

## For readers

Picozzi's central point is that Lemma 3.1 omits an amplitude-curvature term, so exactness requires ∇²√ρ = 0. The Reply accepts this point. The disputes concern whether the specific counterexamples apply to the Correction and to the later construction.
