# The Three Barriers — a short primer

Why this matters for the project: any proof of P≠NP imported from another field must
evade all three barriers below. Each barrier is a **meta-theorem**: "no proof with
property X can resolve P vs NP." Each was discovered by noticing that every known
technique of its era shared property X. This is the checklist to run any candidate
idea against *before* investing in it.

---

## 1. Relativization — Baker–Gill–Solovay (1975)

**The property:** a proof *relativizes* if it still works when every machine is given
access to an arbitrary oracle A (a black box answering membership queries).
Diagonalization and simulation arguments — the entire toolkit inherited from
computability theory — all relativize.

**The theorem:** there exist oracles A and B such that P^A = NP^A and P^B ≠ NP^B.
So no relativizing argument can settle the question either way.

**What it killed:** pure diagonalization. Any argument that treats computation as a
black box.

**First escape:** arithmetization — encoding computations as low-degree polynomials —
gave IP = PSPACE (Shamir 1990), a provably non-relativizing result.

## 2. Natural Proofs — Razborov–Rudich (1994)

**The property:** a circuit lower bound proof is *natural* if the hardness property
it defines on Boolean functions is:

- **constructive** — decidable in poly time given the function's truth table,
- **large** — holds for a random function with non-negligible probability,
- **useful** — implies the function has no small circuits.

**The theorem:** if pseudorandom functions exist (believed; follows from hardness of
factoring), then no natural property proves super-polynomial circuit lower bounds —
because the property itself would be an efficient distinguisher between pseudorandom
and truly random functions, breaking the PRF.

**What it killed / kills:** essentially all combinatorial lower-bound techniques of
the 1980s (Razborov's own monotone-circuit method included). **This is the barrier
most dangerous to the statistical-physics route**: physics-style arguments tend to
show "random instances/functions are hard according to a measurable statistic" —
that is constructivity + largeness, the exact signature that self-destructs.
Landscape arguments (OGP) currently avoid it only because they prove hardness for
*restricted algorithm classes*, not all of P. Any push to "all poly-time algorithms"
must answer: why doesn't this naturalize?

**Escape routes:** proofs exploiting the *specific* structure of one function (not a
large property); non-constructive properties.

## 3. Algebrization — Aaronson–Wigderson (2008)

**The property:** a proof *algebrizes* if it holds relative to any oracle A together
with low-degree polynomial extensions Ã of A. This captures relativization *plus*
the arithmetization trick that broke it.

**The theorem:** P vs NP (and most neighboring questions) cannot be resolved by any
algebrizing technique. The IP = PSPACE breakthrough, generalized, hits its own wall.

**What it killed:** hope that interactive-proof-style arithmetization alone would
climb to P≠NP.

## The proof-of-concept escape: Williams (2011)

Ryan Williams proved **NEXP ⊄ ACC⁰** with a technique that provably evades all three
barriers — the "algorithmic method": a *faster-than-trivial satisfiability algorithm*
for a circuit class is converted, via diagonalization + hardness magnification
machinery, into a lower bound against that class. Ironic given the goal: the known
way past the barriers runs through designing algorithms. This result is the
existence proof that barrier-evading lower bounds are possible at all.

## The checklist for any imported result

1. Does the argument work with an oracle bolted on? → dies at relativization.
2. Does it define an efficiently-checkable property true of most functions/instances?
   → dies at natural proofs.
3. Does it survive low-degree extensions of oracles? If it's "just algebra over the
   transcript," → dies at algebrization.
4. Is it average-case over a distribution? Then it doesn't *directly* give worst-case
   P≠NP — but average-case NP-hardness against **all** poly-time algorithms would
   imply P≠NP (see the OGP deep-dive doc, Stage 4).

## Reading (in order)

1. **Aaronson, "P =? NP" (2016 survey)** — the single best primer; covers all three
   barriers, Williams' escape, and GCT in ~100 readable pages.
   https://www.scottaaronson.com/papers/pnp.pdf
2. **Arora–Barak, *Computational Complexity* (2009)** — Ch. 3.4 (relativization),
   Ch. 23 (natural proofs). Textbook treatment with proofs.
3. **Baker–Gill–Solovay, "Relativizations of the P=?NP question"** (SIAM J. Comput.
   1975) — short, original, still readable.
4. **Razborov–Rudich, "Natural Proofs"** (JCSS 1997) — the original; read after the
   Arora–Barak chapter.
5. **Aaronson–Wigderson, "Algebrization: A New Barrier in Complexity Theory"**
   (ToC 2009) — skim §1–2 for the statement and intuition.
6. **Williams, "Non-uniform ACC circuit lower bounds"** (JACM 2014) — skim the
   introduction only, to see what an actual barrier-evading proof looks like.
