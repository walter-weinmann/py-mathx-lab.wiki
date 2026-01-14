Use these checklists as issue bodies. They are designed to be pasted 1:1.

**Naming:** `Phase 2: E0xx — <short title>`  
**Labels:** `phase-2` + `group-b`/`group-c` + optional `docs`, `perf`

---

## Universal checklist (all Phase 2 experiments)

- [ ] Reproducible run (same params → same outputs)
- [ ] `out/e###/params.json` complete (all knobs stored)
- [ ] `out/e###/report.md` includes:
  - [ ] Summary
  - [ ] Method (what exactly was computed)
  - [ ] Interpretation (what the plots mean)
  - [ ] Caveats (finite-range, sampling, probabilistic claims, etc.)
- [ ] At least one “hero” figure exists and is referenced
- [ ] Docs/gallery entry is consistent (tags valid; links; references)

---

# Group B — Primality & Factorization

## E012 — Fermat pseudoprimes / Carmichael effect

- [ ] Report separates: **Fermat test** (no uniform error bound) vs **Miller–Rabin** (bounded error for random rounds)
- [ ] Includes ≥2 counterexamples (e.g., 341; 561)
- [ ] `params.json` stores base/round policy (fixed list or random k + sampling rule)
- [ ] Correctness cross-check for small range vs trusted reference (sieve/trial division)
- [ ] Figure/table: “Fermat passes but MR fails” is obvious
- [ ] Short explanation why Carmichael numbers pass Fermat when gcd(a, n)=1
- [ ] Caveats: base bias; small-N regime; sampling artifacts
- [ ] Docs: link related experiments (E048; E018/E045)

---

## E015 — Wilson test infeasibility

- [ ] Scope: demonstrate infeasibility (runtime/space), not “a better primality test”
- [ ] `params.json` includes max n / time budget / sample counts
- [ ] Runtime plot: runtime (or operation count) vs n (log scale if needed)
- [ ] Report: “correct but impractical”
- [ ] Caveat: factorial bigint dominates
- [ ] CI tests only for small n (correctness), no huge factorials
- [ ] Docs: link related experiments (E016; E045)

---

## E016 — Trial division vs Miller–Rabin scaling

- [ ] Deterministic vs probabilistic components are explicit
- [ ] Benchmark uses identical input sets (random odd ints or semiprime-heavy)
- [ ] `params.json` stores: trial division bound B; MR rounds/base list
- [ ] Correctness cross-check for small n vs trusted reference
- [ ] Figure: runtime vs bitlength (or n-size) with CI-safe limits
- [ ] Report: where trial division “tips over” and why that matters in a pipeline
- [ ] Caveats: randomness; CPU variance
- [ ] Docs: link related experiments (E045; E046)

---

## E018 — Miller–Rabin base choice counterexamples

- [ ] Goal: show weak/too-few base choices yield false primes (counterexample-driven)
- [ ] Includes ≥2 concrete numbers + which base sets fail
- [ ] Base strategy is explicit (fixed list vs random k) and documented exactly
- [ ] Error statement discipline:
  - [ ] random MR: error ≤ 4^-k
  - [ ] fixed list: “guarantee only if theorem/range stated”; otherwise label heuristic
- [ ] Figure/table: false-prime rate or “witness found by base index”
- [ ] Correctness checked vs trusted reference for a small range
- [ ] Docs: link related experiments (E045; E012)

---

## E043 — Pollard–rho runtime variability

- [ ] Report states probabilistic nature + knobs + verification plan
- [ ] `params.json` stores: max iterations/attempt, restarts, seed policy
- [ ] Verification: factors multiply back to n (also covered by tests)
- [ ] Inputs: define semiprime sets (bitlength buckets) for comparable runs
- [ ] Figure: runtime distribution over seeds/inputs (histogram or ECDF)
- [ ] Report: why runtime varies (cycles, gcd hits, input structure)
- [ ] Caveats: randomness; non-reproducible without seed; CI limits
- [ ] Docs: link related experiments (E046)

---

## E044 — Solovay–Strassen vs Miller–Rabin

- [ ] Report defines both as probabilistic; error bounds are stated correctly
- [ ] `params.json` includes rounds k and base sampling rule
- [ ] Correctness cross-check for small range
- [ ] Figure: runtime vs error guarantee (k) and/or runtime vs bitlength
- [ ] Counterexamples (if used) are documented clearly
- [ ] Caveats: implementation details (e.g., Jacobi symbol) strongly affect performance
- [ ] Docs: link related experiments (E018; E045)

---

## E045 — Deterministic 64-bit MR base sets

- [ ] Claim discipline: “deterministic for 64-bit” only if base list + range are stated
- [ ] `params.json` stores the base list explicitly
- [ ] Tests:
  - [ ] many random 64-bit odds vs trusted reference (partial range)
  - [ ] targeted edge cases (Carmichael, strong pseudoprimes)
- [ ] Optional figure: speed vs probabilistic MR(k)
- [ ] Report explains why that base set is chosen and what guarantee it has
- [ ] Docs: link related experiments (E018)

---

## E046 — Prime-testing pipeline (trial div + MR + rho + verify)

- [ ] Report uses pipeline structure:
  - [ ] trivial cases → trial division → MR → factor step → verify
- [ ] `params.json` stores all knobs: trial div bound; MR rounds/bases; rho iterations/restarts; seed policy
- [ ] Correctness: product-of-factors == n and terminal factor primality
- [ ] CI-safe mode triggers key branches:
  - [ ] prime
  - [ ] composite with small factor
  - [ ] composite factored by rho
- [ ] Figure: pipeline outcome breakdown and/or runtime breakdown
- [ ] Caveats: heuristics/randomness; “d = n” retry behavior
- [ ] Docs: link related experiments (E016; E043)

---

## E047 — Fermat numbers (Pépin test)

- [ ] Report includes definition Fn = 2^(2^n) + 1 and the “conjecture fails at F5” story
- [ ] Pépin test is implemented correctly and claim is phrased within the known theorem
- [ ] For small n: show compositeness evidence (factor/witness) where feasible
- [ ] `params.json` stores: max n; modexp method; fallback strategy
- [ ] Figure: growth/feasibility (n vs runtime) and/or “found factors” table
- [ ] Caveats: enormous growth ⇒ very small n only; CI-safe bounds
- [ ] Docs: link related experiments (E012; E046)

---

## E048 — Carmichael numbers (Korselt scan + MR witnesses)

- [ ] Report states Korselt criterion (squarefree + (p−1)|(n−1) for all prime p|n)
- [ ] Algorithm described: candidate generation (family/scan strategy)
- [ ] Cross-checks/tests:
  - [ ] every found n is composite
  - [ ] every found n satisfies Korselt
- [ ] MR demonstration: Fermat passes but MR finds a witness (show in report)
- [ ] `params.json` stores scan range/generation strategy and MR bases/rounds
- [ ] Figure: count Carmichaels up to X or “Fermat liar rate” vs X
- [ ] Caveats: generation bias; finite X
- [ ] Docs: link related experiments (E012; E018; E045)

---

# Group C — Prime Counting / Bounds / Races / Residue Classes

## E019 — Prime density / PNT-style visualization

- [ ] Report separates “asymptotic statement” vs “finite-range behavior”
- [ ] Report defines exactly what is plotted (e.g., π(x)/(x/log x) or π(x) − x/log x)
- [ ] Sampling documented (linear vs log grid) and stored in `params.json`
- [ ] Figure labels: axes + log-scale clearly indicated if used
- [ ] Report: approach-to-1 (or approach-to-baseline) and observed fluctuations
- [ ] Caveats: small-x regime; sampling changes impression
- [ ] Docs: link related experiments (E020; E021)

---

## E020 — π(x) vs Li(x)

- [ ] Report defines Li(x) and the numerical approximation approach
- [ ] Computation described: π(x) via sieve/prime list; Li(x) via numeric approximation
- [ ] `params.json` stores x_max and grid definition
- [ ] Figures:
  - [ ] π(x) and Li(x)
  - [ ] Δ(x) = π(x) − Li(x)
- [ ] Report: sign changes? If none: “not observed up to X”
- [ ] Caveats: numeric approximation error; finite range
- [ ] Docs: link related experiments (E021; E019)

---

## E021 — Explicit bounds sanity checks

- [ ] Report states the bound inequality, validity range, and source reference
- [ ] Numerical verification: check inequality on the grid; report first violation witness or “none observed”
- [ ] “Meaningful range” criterion (e.g., ≤5% relative gap) is defined and reported
- [ ] Figures:
  - [ ] π(x) with bound(s) on same plot
  - [ ] optional: relative gap plot
- [ ] Report states: “verification is not a proof”
- [ ] `params.json` stores bounds, thresholds, and meaningful-range criterion
- [ ] Docs: link related experiments (E019; E020)

---

## E022 — Prime race mod 4

- [ ] Report defines π(x;4,1) and π(x;4,3) (exclude 2 explicitly)
- [ ] Sampling choice documented (linear vs log grid)
- [ ] Figure: D(x) = π(x;4,3) − π(x;4,1) with sign-change markers if present
- [ ] Report: finite-range bias vs asymptotic expectations
- [ ] Caveats: “apparent stability may flip later” + cutoff limitations
- [ ] Docs: link related experiments (E023)

---

## E023 — Residue class distribution mod q

- [ ] Report specifies q and whether you include only gcd(a,q)=1 residues (reduced system)
- [ ] Method: count primes up to x_max; assign to classes; store params in `params.json`
- [ ] Figure choice is clear:
  - [ ] π(x;q,a) curves, or
  - [ ] heatmap / stacked lines (depending on implementation)
- [ ] Baseline stated as expectation ≈ Li(x)/φ(q) (baseline, not proof)
- [ ] Caveats: finite range; grid bias; gcd handling pitfalls
- [ ] Docs: link related experiments (E022; E021)
