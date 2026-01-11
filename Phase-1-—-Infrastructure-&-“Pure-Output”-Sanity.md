**Goal:** Close a first, fully reliable slice of the repo **without deep math**: stable artifacts, readable figures, usable `report.md`, and consistent docs/gallery.

Phase 1 is intentionally “mechanical”:
- run → artifacts → readability → short report → docs/gallery consistency
- careful language (“observed up to …”, no overclaims)

Related:
- [[Home — py-mathx-lab Wiki]]
- [[Phase 2 — Overview (Elementary Number Theory)]]
- [[Phase 2 — Issue Templates (copy/paste)]]

---

## Scope (what we close in Phase 1)

Phase 1 includes **Group A (Visual/Toy)** plus **one “toy analytics” experiment**:

**Group A — Visual/Toy**
- **E024** Ulam spiral
- **E124** Klauber triangle
- **E125** Sacks spiral
- **E126** Hexagonal number spiral

**Toy analytics (infra-focused)**
- **E019** Prime density / PNT-style plot (**Phase-1 version**: finite-range sanity, minimal theory)

---

## What Phase 1 is NOT

- Not a proof-writing phase
- Not the place for deep asymptotics, bounds, or races
- Not the place for complex performance tuning (only “CI-safe defaults”)

---

## Phase 1 Definition of Done (DoD)

Phase 1 is “closed” when:

- All 5 experiments run locally without manual intervention
- Each produces a complete `out/e###/` folder (contract below)
- Default params are **CI-safe** (no accidental multi-minute runs)
- Figures are readable (including thumbnails)
- `report.md` meets the Phase-1 minimum standard
- Docs build + tests/lint/typing run clean (no new warnings/errors)
- No experiment writes outside `out/e###/`

---

## Phase-1 Master Checklist (apply to every Phase-1 experiment)

> Create this as the checklist body for each GitHub issue, then add the experiment-specific checklist below.

### A) Run & Artifacts (Output Contract)
- [ ] Experiment runs end-to-end (local)
- [ ] Unique output folder is created: `out/e###/`
- [ ] `out/e###/params.json` is written
- [ ] `out/e###/report.md` is written
- [ ] `out/e###/figures/` exists
- [ ] At least one PNG figure is saved
- [ ] Figure file names are stable and descriptive (no random hashes)
- [ ] No silent failures: missing figure/report → non-zero exit / exception
- [ ] Optional (if supported): `out/e###/manifest.json` is written/updated

**Done for A:** after one run, `out/e###/` is complete and consistent.

### B) Parameters & Reproducibility
- [ ] `params.json` contains all runtime parameters that affect results/runtime (e.g. `n_max`, `x_max`, `grid_type`, `layers`, `size`, `sample_size`)
- [ ] If randomness exists: `seed` is a parameter and is persisted
- [ ] There is a CI preset (small/fast) and optionally a local preset (bigger), or at least CI-friendly defaults
- [ ] Default runtime is acceptable (no accidental 10-minute runs)
- [ ] A second run with identical params yields the same artifact structure (and identical figures if deterministic)

**Done for B:** runs are comparable and repeatable; CI stays stable.

### C) Figure Quality (Readability)
- [ ] Every figure has a clear title including key params (`n_max`, `x_max`, `size`, `layers`)
- [ ] Axes are either labeled or intentionally omitted with an explanation (spirals often omit axes)
- [ ] Linear/log scales are clearly indicated
- [ ] Legend is only present when it adds meaning
- [ ] Overplotting handled (marker size / alpha / downsampling)
- [ ] Export resolution is high enough (thumbnail + full size)
- [ ] No clipped labels (tight layout / bbox handling)

**Done for C:** the plot is roughly understandable without extra context.

### D) `report.md` Minimum Standard (Phase-1 level)
- [ ] **Summary** (3–6 sentences): what is shown, main observation
- [ ] **Parameters** (bullets): key parameters + values
- [ ] **Key observations** (2–5 bullets): concrete and checkable
- [ ] **Interpretation** (1 paragraph): cautious interpretation (no overclaim)
- [ ] **Caveats** (≥4 bullets): finite N, sampling bias, visualization artifacts, “pattern finding”
- [ ] No absolute claims (“proves”, “always”); use “observed up to …”
- [ ] If multiple figures: one-line “Figure guide” (Fig 1 …, Fig 2 …)

**Done for D:** short, but publishable.

### E) Docs Page & Consistency
- [ ] Experiment doc uses the same structure as E024:
  - Goal / Method / Results / Interpretation / Caveats / References / Related
- [ ] Tags are valid (only from `docs/tags.md`)
- [ ] “Related experiments” has 2–6 meaningful links
- [ ] References: 1–3 solid sources are enough (no link dump)
- [ ] No broken internal links (images/reports/refs)

**Done for E:** docs build clean and the section feels consistent.

### F) Phase-1 Batch Sanity
- [ ] All 5 experiments (E024/E124/E125/E126/E019) run in sequence (local)
- [ ] Standard targets run clean: tests + lint/format + typing + docs build
- [ ] Gallery thumbnails: each experiment has a sensible hero (not too dark/overfilled)
- [ ] No writes outside `out/e###/` (no stray files)

**Done for F:** Phase 1 is closed: reproducible, CI-safe, output-clean.

---

## Experiment-specific issue checklists

### E024 — Ulam Spiral (Phase 1)
- [ ] Run & artifacts: `out/e024/` complete (`params.json`, `report.md`, ≥1 PNG)
- [ ] `params.json` fully captures run settings (N / grid size / seed if any)
- [ ] Figure readability: title, annotations, markers readable (no “micro-dots without context”)
- [ ] Plot semantics are explicit (in caption or report):
  - what is a “prime” marker?
  - what is the coordinate mapping / spiral definition?
- [ ] `report.md`:
  - [ ] Summary (3–6 sentences)
  - [ ] Interpretation: brief “why diagonals?” (heuristic/observational is fine)
  - [ ] Caveats: finite N, raster artifacts, sampling bias (square window)
- [ ] Docs: tags valid; Related experiments links to E124–E126
- [ ] Gallery: choose a hero that reads well at thumbnail size

### E124 — Klauber Triangle (Phase 1)
- [ ] CLI parameter sanity: `--size` works (default 301) and appears in `params.json`
- [ ] Define a run matrix (recommended): size = 101 / 301 / 501 (at least one required)
- [ ] Figure design: make prime streaks visible (downsampling/alpha for large sizes)
- [ ] `report.md`: include a small table/listing with:
  - prime counts and total numbers for the chosen sizes
- [ ] Interpretation: what lines/streaks appear, how it changes with size
- [ ] Caveats: pattern perception, finite size, visualization bias
- [ ] File naming: consistent figure names (e.g. `fig_01_triangle_size_301.png`)
- [ ] Docs page normalized to E024 structure
- [ ] Related experiments: link E024/E125/E126

### E125 — Sacks Spiral (Phase 1)
- [ ] Parameters normalized:
  - [ ] `--n_max` (default 20000)
  - [ ] optionally marker size/alpha as parameters
  - [ ] all stored in `params.json`
- [ ] CI-safe run exists (e.g. `n_max=5000`) in addition to default/local run
- [ ] Mapping correctness is documented:
  - e.g. `r = √n`, `θ = 2π√n` (or the exact implemented mapping)
- [ ] Figure readability:
  - title includes `n_max`
  - axes omitted only if explained in report/caption
  - avoid over-dark/overfilled thumbnails
- [ ] `report.md`: heuristic interpretation (no overclaim), plus standard caveats
- [ ] Docs: Related experiments includes E024/E124/E126 (optional: other quadratic prime visuals)
- [ ] Gallery: pick a hero image that stays readable as a thumbnail

### E126 — Hexagonal Number Spiral (Phase 1)
- [ ] Parameters captured:
  - [ ] `--layers` (default 200)
  - [ ] `--step` (default 1)
  - [ ] both stored in `params.json`
- [ ] Two runs recommended:
  - [ ] layers=80 (fast/CI-like)
  - [ ] layers=200 (hero-quality)
- [ ] Mapping/traversal is documented briefly (code comment or report)
- [ ] Figure readability: primes vs non-primes clearly distinguishable; manage overplotting
- [ ] `report.md`: summary + interpretation comparing to Ulam/Sacks, plus caveats:
  - finite layers
  - step affects visibility
  - geometric distortion / plot scaling choices
- [ ] Docs normalized to E024 structure; Related links to E024/E124/E125
- [ ] Hero + thumbnail check

### E019 — Prime Density / PNT-style Plot (Phase-1 version)
**Phase-1 goal:** artifacts + plot sanity + CI-safe params.  
**Math in report:** only define π(x) and state that `x/log x` is a heuristic; emphasize finite-range.

- [ ] Run & artifacts: `out/e019/` complete (`params.json`, `report.md`, ≥1 PNG)
- [ ] CI-safe preset: choose `x_max` and grid density so it’s safe in CI
- [ ] `params.json` contains:
  - [ ] `x_max`
  - [ ] `grid_type` (`linear` or `log`)
  - [ ] `n_grid` (number of points)
  - [ ] optional `sieve_max` / `prime_method`
- [ ] Define exactly what is plotted (2 lines in report):
  - [ ] π(x) = number of primes ≤ x
  - [ ] comparison curve(s): `x/log x` or `π(x)/(x/log x)` or `π(x) - x/log x` (be explicit)
- [ ] Figure readability:
  - title includes `x_max` and grid type
  - axes labeled
  - log scale clearly indicated if used
- [ ] “Finite-range” labeling: include a note like
  - “asymptotic intuition, finite-range plot”
- [ ] `report.md`:
  - [ ] Summary (3–6 sentences)
  - [ ] Key observations (2–4 bullets)
  - [ ] Interpretation: cautious paragraph about slow convergence / small-x dominance
  - [ ] Caveats (≥4 bullets): small-x regime, sampling bias, asymptotics not proven, implementation details affect runtime
- [ ] File naming consistent (e.g. `fig_01_prime_density_xmax_2000000_log.png`)
- [ ] Docs normalized to E024 structure
- [ ] Related experiments: link E020/E021/E022/E023 (links only)

**Done for E019 (Phase 1):** one plot is understandable without context; report has interpretation+caveats; params are CI-safe and fully documented.

---

## Recommended Phase-1 execution order

1. E024  
2. E124  
3. E125  
4. E126  
5. E019  

Then run the Phase-1 batch sanity (Master Checklist section F).

---

## What happens to E019 in Phase 2?

In Phase 2, E019 is *upgraded* via the natural next experiments:
- E020 (Li(x) and Δ(x))
- E021 (explicit bounds + “meaningful range”)
- E022/E023 (races and residue classes)

This avoids maintaining two competing “versions” of E019.
