# Statistical Physics & the Overlap Gap Property — deep dive

The route from subset sum toward P≠NP through statistical physics, mapped as four
stages, then a sequenced reading plan. Companion doc: `barriers-primer.md` — run
every idea from here against that checklist.

## Why this route is formally licensed

P vs NP is a worst-case question, but there is a real bridge from random instances:

> If some distributional problem in NP is hard **on average** for **all**
> poly-time algorithms, then P ≠ NP.

(Contrapositive: P = NP makes every NP problem easy on every input, hence on
average.) So proving average-case hardness *suffices*. The physics program attacks
exactly that: random instances of subset-sum-shaped problems. The catch, developed
in Stage 4, is that current techniques prove hardness only for *classes* of
algorithms — and the natural-proofs barrier is waiting at the end of the road.

---

## Stage 1 — The equivalence: number partitioning IS a random energy model

Number partitioning (NPP) = subset sum with random inputs, target = half the total.
Physicists treat the discrepancy of a partition as an *energy*; the 2^n partitions
form a landscape.

- **Mertens (PRL 1998)**: NPP has an easy/hard phase transition in κ = (bits per
  number)/n — the control parameter is input density, matching what CS knows
  (dense subset sum is poly-solvable).
- **Borgs–Chayes–Pittel (2001)**: the phase transition and finite-size scaling
  proven rigorously. https://dl.acm.org/doi/10.1002/rsa.10004
- **Bauke–Franz–Mertens**: conjecture that NPP's energy landscape is *statistically
  identical* to Derrida's Random Energy Model — energies of different partitions
  behave like i.i.d. random variables. https://arxiv.org/pdf/cond-mat/0402010
- **Proved** — the "local REM conjecture": Borgs–Chayes–Mertens–Nair
  (https://arxiv.org/pdf/cond-mat/0501760) and Bovier–Kurkova
  (https://arxiv.org/pdf/cond-mat/0504366).

**Meaning:** NPP's landscape carries *zero exploitable correlation* — knowing the
energy of one partition tells you nothing about its neighbors. This is the deepest
known structural statement of *why* random subset sum resists algorithms, and it is
exactly the "two systems proven the same" pattern: a discrete-math object and a
spin-glass model shown to be one object.

## Stage 2 — Solution-space geometry (the vocabulary)

Random constraint satisfaction problems undergo *structural* phase transitions below
the satisfiability threshold: solutions shatter into exponentially many well-separated
clusters (dynamical/condensation transitions; 1RSB — one-step replica symmetry
breaking). Key entries:

- Mézard–Parisi–Zecchina, survey propagation & the cavity method (Science 2002).
- Krzakala–Montanari–Ricci-Tersenghi–Semerjian–Zdeborová, the CSP phase diagram
  (PNAS 2007).
- **Ding–Sly–Sun (2015)**: the k-SAT threshold proven exactly where the cavity
  method predicted — physics machinery made rigorous, again.

The working hypothesis of the era: *shattering is why algorithms fail*. Stage 4
shows this hypothesis is false in general — which is where it gets interesting.

## Stage 3 — OGP: landscape geometry as a rigorous lower-bound machine

The **Overlap Gap Property**: every pair (or m-tuple) of near-optimal solutions has
overlap either ≥ b or ≤ a — a forbidden middle band (a, b). The near-optimal set is
topologically disconnected at intermediate similarity. Stable algorithms — whose
output moves continuously as the input is interpolated — cannot land in such a set:
walking the interpolation path would force an overlap value inside the forbidden gap.

- **Gamarnik–Sudan (2014)**: OGP for independent sets in sparse random graphs kills
  local algorithms; refuted a conjecture that local algorithms reach the optimum.
- **Refinements**: multi-OGP and ensemble-OGP give nearly *sharp* algorithmic
  thresholds — e.g. for Ising p-spin and random k-SAT
  (https://arxiv.org/pdf/2309.09913), online algorithms for independent sets
  (https://arxiv.org/pdf/2504.11450), strong low-degree hardness
  (https://arxiv.org/pdf/2501.06427).
- **Algorithm classes provably defeated by OGP**: local algorithms / factors of
  i.i.d., low-degree polynomials, approximate message passing, Lipschitz/stable
  algorithms, online algorithms, low-depth Boolean circuits, low-depth QAOA.
- **The converse — this is the profound part**: in mean-field spin glasses, *absence*
  of OGP comes with matching algorithms (Subag; Montanari's AMP achieves the Parisi
  ground state for SK; El Alaoui–Montanari–Sellke). For stable algorithms, OGP is not
  just an obstruction, it is *the* obstruction — a genuine equivalence between a
  geometric property and algorithmic tractability.
- **NPP specifically — Gamarnik–Kızıldağ (2021)**: random NPP exhibits m-OGP; stable
  algorithms cannot beat discrepancy 2^{-Θ(n)}-ish scales, while the best known
  algorithm (Karmarkar–Karp differencing, 1982) achieves only 2^{-Θ(log²n)}.
  https://arxiv.org/pdf/2103.01369
  The **statistical-computational gap** for subset sum: existence proofs guarantee
  discrepancy 2^{-Θ(n)}, algorithms deliver 2^{-Θ(log²n)}, and nothing in between is
  achieved or ruled out for general poly-time algorithms. This gap is *the* open
  frontier where subset sum's structure is load-bearing.

The modern survey pair:

- Gamarnik, "The Overlap Gap Property: a topological barrier to optimizing over
  random structures" (PNAS 2021) — the canonical entry point.
- Gamarnik, "Turing in the shadows of Nobel and Abel" (AMS Notices 2025) — the
  current state of the physics↔algorithms story, written for mathematicians.
  https://arxiv.org/abs/2501.15312

## Stage 4 — The frontier: what stands between OGP and P≠NP

Three honest obstacles, in increasing depth:

**(a) Landscape ≠ hardness — two proven counterexamples.**

- **XOR-SAT**: random XOR-SAT has a fully shattered, OGP-style solution landscape —
  and is solvable in poly time by Gaussian elimination. Algebraic structure tunnels
  straight through geometric barriers. Any landscape-based hardness claim must
  explain why no algebraic shortcut exists — and for subset sum over ℤ, lattice
  reduction (LLL, Lagarias–Odlyzko) *is* such a shortcut in the low-density regime.
- **Symmetric binary perceptron**: typical solutions are frozen — isolated points,
  the most hostile landscape imaginable (Perkins–Xu / Abbe–Li–Sly:
  https://onlinelibrary.wiley.com/doi/10.1002/rsa.21202) — yet efficient algorithms
  succeed, by finding *rare, dense, well-connected clusters* that typical-case
  landscape analysis is blind to (Abbe–Li–Sly, STOC 2022:
  https://arxiv.org/abs/2111.03084).

Moral: hardness cannot be read off the geometry of *typical* solutions. Algorithms
are attracted to atypical structure. Any P≠NP-grade argument must control **all**
of the solution space an algorithm could target.

**(b) Algorithm classes vs all of P.** OGP defeats stable/local/low-degree
algorithms. Gaussian elimination and LLL are *unstable* — tiny input changes flip
outputs entirely — and sit outside every class OGP touches. Nobody currently has a
formalism for "all poly-time algorithms" via landscape geometry, and

**(c) the natural-proofs barrier predicts why that's hard**: a landscape statistic
that (i) is efficiently computable from the instance and (ii) holds for random
instances is exactly the constructive+large signature that would break pseudorandom
functions. An OGP-to-all-of-P argument must be non-natural — e.g., by exploiting
problem-specific structure rather than a generic statistic. Nobody knows how.

**(d) The one bridge back to worst-case**: Ajtai (1996) proved worst-case ↔
average-case reductions for lattice problems (SIS; later LWE, Regev 2005). This is
the *only* known family where random-instance hardness provably implies worst-case
hardness — and subset sum is lattice-adjacent (knapsack lattices). If landscape
methods ever prove average-case hardness of SIS-type problems against all poly-time
algorithms, worst-case lower bounds follow. This is arguably the most promising
narrow passage on the whole map — and it runs directly through subset sum's home
territory.

---

## Reading plan

### Phase A — Orientation (1–2 weeks)

| # | What | Why |
|---|------|-----|
| 1 | Aaronson, "P =? NP" survey (2016) | Frame + barriers; read alongside `barriers-primer.md` |
| 2 | Gamarnik, "Turing in the shadows of Nobel and Abel" ([arXiv:2501.15312](https://arxiv.org/abs/2501.15312)) | The 2025 state of physics↔algorithms in 9 pages |
| 3 | Gamarnik, OGP survey (PNAS 2021) | The canonical technical overview |
| 4 | Moore–Mertens, *The Nature of Computation*, ch. 12–14 | Best book-level bridge; Mertens = the NPP physicist |

### Phase B — The NPP ↔ REM equivalence (2–3 weeks)

| # | What | Why |
|---|------|-----|
| 5 | Mertens, "Phase transition in the NPP" (PRL 1998) + "A physicist's approach to number partitioning" (2001) | The original correspondence |
| 6 | Borgs–Chayes–Pittel (2001) ([doi](https://dl.acm.org/doi/10.1002/rsa.10004)) | The rigorous phase transition |
| 7 | Bauke–Franz–Mertens ([cond-mat/0402010](https://arxiv.org/pdf/cond-mat/0402010)); local REM proofs ([cond-mat/0501760](https://arxiv.org/pdf/cond-mat/0501760), [cond-mat/0504366](https://arxiv.org/pdf/cond-mat/0504366)) | The proven equivalence — skim proofs, absorb statements |
| 8 | Gamarnik–Kızıldağ ([arXiv:2103.01369](https://arxiv.org/pdf/2103.01369)) | OGP in NPP; the modern hardness statement for subset sum |

### Phase C — OGP machinery (3–4 weeks)

| # | What | Why |
|---|------|-----|
| 9 | Gamarnik–Sudan, "Limits of local algorithms over sparse random graphs" (2014) | The first OGP lower bound |
| 10 | Kunisky–Wein–Bandeira, low-degree method notes (arXiv:1907.11636) | The companion hardness formalism |
| 11 | Huang–Sellke branching-OGP; sharp thresholds ([arXiv:2309.09913](https://arxiv.org/pdf/2309.09913)) | State of the art on tightness |
| 12 | Montanari, "Optimization of the SK Hamiltonian" (2019); El Alaoui–Montanari–Sellke | The converse: no OGP ⇒ algorithms exist |

### Phase D — The frontier (ongoing)

| # | What | Why |
|---|------|-----|
| 13 | Abbe–Li–Sly ([arXiv:2111.03084](https://arxiv.org/abs/2111.03084)); Perkins–Xu ([RSA 2024](https://onlinelibrary.wiley.com/doi/10.1002/rsa.21202)) | Landscape ≠ hardness: the perceptron counterexample |
| 14 | XOR-SAT clustering vs Gaussian elimination (see Moore–Mertens ch. 14) | The algebraic-shortcut counterexample |
| 15 | Bogdanov–Trevisan, "Average-case complexity" (FnT TCS 2006) | Formal average-case ⇒ worst-case landscape |
| 16 | Ajtai '96 / Regev '05 worst-to-average for lattices | The only proven random→worst-case bridge; subset-sum-adjacent |
| 17 | Reread `barriers-primer.md` §2 | Does your candidate argument naturalize? |

## Open problems this route currently owns

1. **Close the NPP gap**: is Karmarkar–Karp (2^{-Θ(log²n)}) optimal among *all*
   poly-time algorithms? Even extending OGP hardness to any class containing
   LLL-style unstable algorithms would be a major result.
2. **Any problem, any distribution**: prove average-case hardness against all
   poly-time algorithms (⇒ P≠NP). Must be non-natural; no known approach.
3. **Characterize when landscape predicts hardness**: a theory that explains
   XOR-SAT and the perceptron as principled exceptions, not embarrassments.
4. **Landscape hardness for SIS/LWE-type problems**: would transfer to worst-case
   via Ajtai/Regev — the narrow passage where average-case methods could touch
   worst-case complexity.

## Subset sum's position on this map

Random subset sum / NPP is simultaneously: (i) the problem with the *proven* REM
equivalence, (ii) a problem with a proven m-OGP and a wide statistical-computational
gap, (iii) the classical target of the *unstable* algorithms (LLL, differencing)
that landscape methods can't yet touch, and (iv) lattice-adjacent, hence next door
to the only worst-to-average bridge in existence. That combination is why it's a
better vantage point for this program than SAT — everything this route can and
cannot yet do is visible from here.
