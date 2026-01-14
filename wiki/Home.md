Welcome to the **py-mathx-lab** project wiki.

This wiki is the “control room” for keeping the repository consistent: experiments, outputs, docs/gallery, and the learning path (easy → hard) that matches the math prerequisites.

---

## Quick links

- **Experiments gallery** (read-first for results)
- **Experiment status** (what’s validated / what needs work)
- **Getting started** (how to run one experiment)
- **Development** (style, linting, tests, docs build)
- **API reference** (reusable modules; excludes experiment scripts)
- **Tags** / **References** (docs hygiene)

Phases:
- [[Phase 1 — Infrastructure & Output Contract]]
- [[Phase 2 — Overview (Elementary Number Theory)]]
- [[Phase 2 — Issue Templates (copy/paste)]]
- [[Phase 3 — Multiplicative Functions & Convolution]]
- [[Phase 4 — Prime Patterns & Progressions]]
- [[Phase 5 — Dirichlet Characters & Gauss Sums]]
- [[Phase 6 — L-functions / Zeta / Zeros]]

> Tip: Keep the phase pages short and operational; put copy/paste checklists into dedicated “Issue Templates” pages.

---

## The “Check & Refine” workflow (how we validate experiments)

For each experiment, confirm four things:

1. **Runs reliably** with default params (CI-safe runtime).
2. Produces the full artifact contract:
   - `params.json`
   - `report.md`
   - `figures/...`
   - logs
3. **Narrative is correct**: what’s shown matches math reality and limitations.
4. **Presentation is consistent**: figure style, LaTeX labels, Markdown formatting, tags, gallery.

### Global setup (do once)
- Maintain a **standard checklist template** applied to every experiment:
  - runtime (target: ~5–15s by default)
  - determinism / seed policy
  - artifact completeness
  - figure naming conventions
  - report structure
  - doc page correctness (tags exist, citations render)
- Tooling targets:
  - `make exp-status` (already exists)
  - optional: `make exp-audit` to run minimal params across a wave and validate outputs

---

## Phase roadmap (easy → hard)

The phases are designed to ramp up the required math knowledge in a sensible order.

### Phase 1 — Infrastructure & “pure output” sanity
**Goal:** ensure the system works before deep math.  
**Group A:** visualization / toy experiments (minimal theory).  
Focus: artifact contract, readable figures, short report + caveats.

### Phase 2 — Elementary number theory: divisibility, primes, modular arithmetic
**Knowledge:** gcd, modular arithmetic, residue classes, basic prime tests.  
- **Group B:** prime testing & factorization pipelines
- **Group C:** prime counting and bounds

Use:
- [[Phase 2 — Overview (Elementary Number Theory)]]
- [[Phase 2 — Issue Templates (copy/paste)]]

### Phase 3 — Multiplicative functions & convolution identities
**Knowledge:** multiplicative functions, prime factorization, Dirichlet convolution.  
**Group D:** φ, μ, τ, σ, ω/Ω, Jordan totients, λ.  
Focus: verify identities on small n; include mini tables in reports.

Suggested internal difficulty order:
1. τ, σ (divisor sums)
2. φ, μ (squarefree filters)
3. ω/Ω (Erdős–Kac visuals)
4. Jordan totients
5. Carmichael λ (most subtle)

### Phase 4 — Primes in patterns and progressions
**Knowledge:** arithmetic progressions, admissibility, heuristics (careful with claims).  
- **Group E:** prime gaps, k-tuples, admissibility, pattern searches
- **Group F:** primes in AP & basic races  
Focus: mod-obstruction correctness; invariants across residue classes.

### Phase 5 — Dirichlet characters & Gauss sums
**Knowledge:** characters mod q, orthogonality, conductor/primitive, Gauss sums.  
- **Group G:** character tables, orthogonality matrices, conductors
- **Group H:** Gauss sums  
Focus: correct normalization; default to simpler moduli when needed.

### Phase 6 — L-functions, zeta, zeros, functional equation
**Knowledge:** Dirichlet L-series, Euler products, critical line numerics.  
- **Group I:** L-series partial sums and Euler products
- **Group J:** zeta via eta, Hardy Z scanning, zero-count proxies, functional equation checks  
Focus: domain-of-validity warnings; numeric stability; sampling vs refinement.

Suggested internal difficulty order:
1. ζ via η (stability + truncation)
2. Euler product breakdown demonstrations
3. Hardy Z scanning (sampling issues)
4. Zero counting vs RVM (interpretation discipline)
5. Functional equation residual checks (most subtle)

---

## Execution plan (waves)

Work in “review waves” so improvements stay coherent:

- **Wave 1:** E001–E024 (toy + early primes)
- **Wave 2:** E025–E051 (patterns + testing/factoring)
- **Wave 3:** E052–E063 (multiplicative functions + convolution)
- **Wave 4:** E064–E081 (characters + prime races)
- **Wave 5:** E082–E093 (zeta / L-function numerics)
- **Wave 6:** E094–E123 (new block; re-check after fixes)

### Strict pipeline per wave
1. Run: `make run EXP=...` with defaults
2. Artifact audit: verify `params.json` / `report.md` / `figures/`
3. Quick math sanity: 3–5 invariants (small-n checks)
4. Docs alignment: tags, citations, Markdown formatting hygiene
5. Gallery check: rebuild docs and confirm no empty tiles

### Promote experiments to “validated”
Add a tiny status marker in the status page (notes column):
- `OK` / `OK (slow)` / `needs refactor` / `needs theory note`

---

## Output quality rubric (keep the style consistent)

For each experiment, you should be able to answer in one sentence:

- what object is measured,
- why it matters,
- what the plot shows,
- what can mislead.

If an experiment can’t be summarized like that, it needs refinement.

---

## How to work with GitHub issues (recommended)

For each experiment:
1. Create one issue: `Phase X: E0xx — <short title>`
2. Paste the relevant checklist from the phase templates page
3. Add labels:
   - `phase-x` + `group-y`
   - optional `docs`, `perf`

Start with: [[Phase 2 — Issue Templates (copy/paste)]]

