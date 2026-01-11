# Phase 2 — Overview (Elementary Number Theory)

Phase 2 closes a coherent slice of the repository: reusable number-theory tooling, reproducible experiments, and reports that are explicit about probabilistic claims and finite-range behavior.

**This phase has two groups:**
- **Group B:** Primality & factorization pipelines
- **Group C:** Prime counting / bounds / races / residue classes

See also: [[Phase 2 — Issue Templates]]

---

## Scope

### Group B — Primality & Factorization Pipelines
- **E012** Fermat pseudoprimes / Carmichael effect
- **E015** Wilson test infeasibility
- **E016** Trial division vs Miller–Rabin scaling
- **E018** Miller–Rabin base choice + counterexamples
- **E043** Pollard–rho runtime variability
- **E044** Solovay–Strassen vs Miller–Rabin
- **E045** Deterministic 64-bit MR base sets
- **E046** Prime-testing pipeline (trial div + MR + rho + verify)
- **E047** Fermat numbers / Pépin test
- **E048** Carmichael numbers (Korselt scan + MR witnesses)

### Group C — Prime Counting / Bounds / Races / Residue Classes
- **E019** Prime density / PNT-style visualization
- **E020** π(x) vs Li(x)
- **E021** Explicit bounds sanity checks
- **E022** Prime race mod 4
- **E023** Residue class distribution mod q

---

## Prerequisites (Phase 1 should already be stable)

Phase 2 assumes the repo’s “output contract” is stable:

- `out/e###/params.json` written
- `out/e###/report.md` written
- `out/e###/figures/` contains at least one PNG
- Docs build is clean (no new warnings), gallery assets are consistent

If Phase 1 isn’t stable, fix that first. Phase 2 depends on reliable runs and readable artifacts.

---

## Minimum background (what Phase 2 assumes you can explain)

**Modular arithmetic toolbox**
- gcd / extended gcd → modular inverse
- modular exponentiation (`pow(a, e, m)`) / square-and-multiply
- congruence `a ≡ b (mod m)` and residue classes
- typical failure cases (gcd ≠ 1, inverse does not exist, invalid modulus, etc.)
- CRT basics (when solvable, how to combine)

**Group B foundations**
- deterministic vs probabilistic algorithms
- explicit error statements for probabilistic tests
- verification (multiply-back) for factorization outputs
- “known counterexample” discipline (e.g., Fermat liars; Carmichael numbers)

**Group C foundations**
- what is meaningful to compare (π(x) vs x/log x; π(x) vs Li(x))
- explicit bounds: validity range, numerical verification ≠ proof
- prime races: finite-range bias, sampling bias (linear vs log grids)

---

## Phase 2 Definition of Done (DoD)

Phase 2 is “closed” when every Phase 2 experiment satisfies:

- [ ] Runs reproducibly; artifacts are complete
- [ ] `report.md` has **Interpretation** + **Caveats**
- [ ] **Probabilistic vs deterministic** claims are declared explicitly (Group B)
- [ ] Bounds / races are reported without asymptotic overclaims (Group C)
- [ ] Docs page is consistent (tags valid; references useful; related experiments linked)
- [ ] Any “verification” is clearly labeled as verification (not proof)

---

## Recommended GitHub workflow

For each experiment:

1. Create one GitHub issue: `Phase 2: E0xx — <short title>`
2. Paste the checklist from: [[Phase 2 — Issue Templates]]
3. Add labels:
   - `phase-2`
   - `group-b` or `group-c`
   - `docs` (if report/docs work is needed)
   - `perf` (if benchmarking/scaling is central)

---

## Report style rules (Phase 2)

- Use “observed up to X”, not “proves”.
- Always state whether a method is deterministic or probabilistic.
- If probabilistic: state the error model you actually use (random rounds vs fixed bases).
- If verifying bounds numerically: explicitly label it as verification (not proof).
- For races/residue classes: document sampling (linear vs log grids) and caveats.

