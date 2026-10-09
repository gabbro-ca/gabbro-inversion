# ADR 0001 (gabbro-inversion): TDBayes samples with BayesBay behind an engine interface; native work starts with the forward kernel

**Status:** accepted
**Date:** 2026-10-08
**Deciders:** aaronjgirard
**Related:** core ADR 0016 (the package family); core
`docs/design/dependency-policy.md` (the BayesBay row and the
trans-dimensional survey of 2026-09-25); `docs/design/tdbayes-plan.md`;
`docs/case-studies/kilauea-2023-joint-inversion.md`

Updated 2026-10-08 16:34 MDT

**Numbering.** This is the first ADR held in this repository. The core
keeps the project's single ADR sequence (0001 to 0065 on 2026-10-08);
if the maintainer prefers one series, this record moves to the core as
its next number, unchanged in content.

## Context

TDBayes is the trans-dimensional Bayesian inversion of surface-wave
dispersion and H/V, one column per map cell (`docs/design/tdbayes-plan.md`).
The maintainer asked on 2026-10-08 whether to add BayesBay (Magrini, He
and Sambridge; BSD-2-Clause) or to write a TDBayes sampler of our own.
The facts at the time of the decision:

- **It runs on our problem.** BayesBay 0.4.0 was installed on Wendian
  (`/projects/cwp/envs/tdbayes`, built on a compute node) and sampled
  three Kilauea cells the same day, with the deterministic inversion's
  forward model (disba) behind it.
- **The hierarchical noise is right once converged.** On a test with a
  known answer the noise estimate was 0.31 to 0.33 in every chain against
  a sample standard deviation of 0.30. The first check had returned 1.39:
  chains that start at a large noise value and move in small steps had
  not converged after a short burn-in. Convergence checks per chain are
  therefore part of every run.
- **Its cost is modest.** Measured on a geop node: the sampler's own
  machinery about 0.6 ms per chain-iteration (a prior-only run), the
  forward model about 1 ms for a cell with phase data only, and 9.6 to
  11.2 ms per chain-iteration for cells with group and H/V. At the full
  Kilauea scale that is about 700 core-hours of sampler machinery in
  about 2700 in all.
- **Under parallel tempering it saves samples only at unit temperature**
  (checked in the source), so its results are correct with tempering on.
- **Gaps, from its source:** no seed argument (the global numpy generator,
  with joblib workers), so runs are not reproducible bit for bit; no
  checkpoint or resume (samples are held in memory until the run ends);
  a 0.x API that still moves (`Target` moved modules recently); a licence
  notice that names no copyright holder (the dependency policy's
  condition before it is declared a dependency); a Cython build; Python
  only.
- **The harder problem is the forward model.** disba is BSD-3-Clause but
  describes itself as a port of routines whose own licence is not a
  standard open-source one, and a forward model is needed whichever
  sampler runs.

## Decision

1. **TDBayes is this package's tool**, not a wrapper with our name on it:
   the data model, the forward wrapper, the priors, the outputs, the
   checks, and the cluster fan-out are ours. The sampler is a backend
   behind a small engine interface (`engine = bayesbay | native`), and no
   BayesBay type crosses that interface into the tool's inputs or
   outputs.
2. **The first engine is BayesBay**, pinned (0.4.0), an optional extra.
   The Kilauea science runs on it.
3. **The first native work is the forward kernel**, not the sampler: a
   clean-room Rayleigh dispersion and ellipticity kernel from the
   published methods, tested against disba as a black box. Whether disba
   is audited for the interim is a separate ADR.
4. **A native sampler is written when the first of these holds:**
   fixed-seed regression tests are required in this package's ci; a 2D
   or 3D parametrization is wanted; runs need checkpoint and restart; or
   the sampler machinery becomes the dominant cost. It is validated
   against the BayesBay engine before it replaces anything: prior-only
   sampling must return the prior (including the distribution of the
   number of layers), near-analytic cases must match, synthetic columns
   with known truth must be recovered alike, and Kilauea cells must give
   the same posteriors within sampling error. BayesBay then becomes the
   reference engine.
5. **BayesBay is declared a dependency only after upstream names the
   copyright holder** of its licence, as the dependency policy requires.

## Consequences

- The science starts now, and the correctness of the trans-dimensional
  moves rests on a published, used implementation rather than on one
  written this week.
- Until the native engine exists, runs are not reproducible bit for bit.
  Tests compare statistics (percentiles and error scales within stated
  tolerances), not bytes.
- Every TDBayes output records the engine and its version.
- The engine interface is kept narrow on purpose, so that the second
  engine is a replacement and not a rewrite of the tool.

## Alternatives considered

- **Write the sampler first.** Weeks of work, and its first validation
  would be agreement with BayesBay anyway.
- **A GPL trans-dimensional code** (BayHunter, TDTbase, RJ_MCMC, MCDisp):
  barred by the dependency policy.
- **Vendor or fork BayesBay** under `third_party/` with a manifest:
  permitted by its licence, but a pinned dependency serves for now, and a
  fork would carry its maintenance.

## Addendum (2026-10-08 16:34 MDT): two faults in the BayesBay 0.4.0 tempering

The statement under Context that BayesBay's results are correct with
tempering on does not hold. Reading `samplers/_samplers.py` while tuning
the Kilauea prototype, we found two faults in `ParallelTempering`:

1. **Burn-in.** `run` passes each round
   `min(swap_every, burnin_iterations - iteration)` to `advance_chain`,
   which compares that count with the chain's global iteration number, so
   samples are saved from the second round on whatever the burn-in. The
   Kilauea prototype of 2026-10-08 kept 11976 samples, which is
   3 x (100000 - 200) / 25: a burn-in of 200 iterations, not the 50000
   asked for.
2. **Swap rule.** The swap exponent is `(1/T1 - 1/T2)` times
   `chain1._log_likelihood_ratio(chain2.current_state)`, and that ratio is
   already divided by $T_1$ (`LogLikelihood.log_likelihood_ratio` tempers
   it). The correct exponent is $(1/T_1 - 1/T_2)(\ell_2 - \ell_1)$; the
   shipped one is that divided by $T_1$, so whenever the first chain drawn
   is hot, unfavourable swaps are accepted too often and detailed balance
   does not hold.

TDBayes runs a subclass, `FixedTempering`, that passes the run's burn-in
and uses the untempered likelihood ratio (in the Kilauea prototype,
`REV2/c22_tdbayes/tdb_cell.py`; `--sampler pt_bb` keeps the shipped class
for comparison). On a known answer (posterior N(0, 1), eight chains on the
BayesBay ladder, swaps every 10 iterations, `tdb_pt_check.py`) it keeps
the expected 12000 samples with a standard deviation of 1.002; the shipped
class keeps 23994. In twenty dimensions, where $E|m|^2 = 20$ exactly and the
likelihood gap between temperatures is larger, the corrected class gives
20.23, plain chains (no tempering) 19.85, and the shipped class 22.23 in
both halves of its samples (22.36 and 22.10): the swap rule alone inflates
the posterior variance by about 11 per cent.

The decision stands: the tool is ours, the engine sits behind an interface,
and the interface carries the corrected sampler. The faults are to be reported
to the BayesBay authors by the maintainer. Every Kilauea TDBayes run before
job 2554078 used the shipped sampler and is superseded.
