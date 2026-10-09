# TDBayes: plan

Updated 2026-10-09 01:48 MDT

Written 2026-10-08. TDBayes is the trans-dimensional Bayesian inversion of
`gabbro-inversion` (working and intended name; no package or repository of
that name was found on PyPI or GitHub on 2026-10-08; the PyPI name `tdbayes`
was reserved by the maintainer on 2026-10-08, a 0.0.0 placeholder). Its first application is the 2023
Kilauea summit array, whose deterministic inversion is recorded in
`docs/case-studies/kilauea-2023-joint-inversion.md`; this plan reads that
document as its starting point.

## 1. Why

The deterministic Kilauea inversion left four things it cannot settle by
construction:

- **Depth.** A synthetic caldera block is recovered laterally but not in
  depth below about $-500$ m; the smoothing weights decide the vertical
  shape, and the lateral weight was a convention (flat ladder).
- **Errors.** The error floors (5 per cent phase, 8 per cent group) and the
  choice of carrying both phase methods at a station cell are imposed.
- **H/V and mode jumps.** They break a derivative-based line search.
- **$V_p/V_s$.** Not resolved below sea level, which the deterministic
  inversion can only show indirectly (a weight test).

A trans-dimensional sampler answers each directly: an interface
probability and a posterior spread in place of smoothing conventions; a
hierarchical error scale per data type in place of floors; no derivatives;
and a $V_p/V_s$ posterior that shows its own non-resolution. For magma
mapping it gives what a single model cannot: the probability that $V_s$ at
a place and depth lies below a threshold.

## 2. The method (first version)

Decisions marked **(default, pending)** are the recommendations of
2026-10-08, to be confirmed by the maintainer.

- **One 1D inversion per cell** of the 100 m map grid **(default,
  pending)**: independent cells, embarrassingly parallel. A 2D or 3D
  Voronoi parametrization is a later version, not this one.
- **Parametrization**, per cell, with BayesBay (Magrini, He and Sambridge;
  BSD-2-Clause; optional extra approved in the core's
  `docs/design/dependency-policy.md`):
  - `Voronoi1D` in depth below the cell surface, 0 to the depth of $-4$ km
    elevation (`hang_abs` of the case study), 2 to 15 cells, `birth_from`
    the neighbour;
  - $V_s$ per Voronoi cell, `UniformPrior` with depth-dependent bounds
    (`position`), wide enough to allow low-velocity zones (about 0.2 to
    4.5 km/s; the bounds to be set from the case study's model range plus
    a margin, not from any external model); decided 2026-10-08 20:55 MDT: the lower
    bound is raised to at least 1.2 km/s below 2 km depth and 1.5 km/s
    below 3 km (generic values), which the Kilauea prototype showed leaves
    the posterior above 2 km unchanged;
    BayesBay checks a `position` bound at each Voronoi nucleus only, so the
    bounds must also be held over each layer's depth range (found
    2026-10-09; see the log);
  - one $V_p/V_s$ per cell **(default, pending)** in a separate
    `ParameterSpace` of dimension 1, `UniformPrior` 1.6 to 2.2; per-layer
    $V_p/V_s$ is a later option;
  - density from Gardner's rule; a half space below the deepest cell.
- **Data**, read from the case study's table (`f value sigma_rel type mode
  cell [depth_m]`), one BayesBay `Target` per data type and method:
  eikonal phase, tomography phase, group, H/V peak **(default, pending:
  in the prototype first, at four times the cost)**. Each `Target` holds
  $\ln d_i / \sigma_i$ and its forward returns $\ln g_i / \sigma_i$, so the
  hierarchical standard deviation is a **scale factor on the stated
  errors** (bounds 0.3 to 5): a posterior near 1 says the stated errors are
  right, and the two phase methods get their own scales, which settles the
  double-row question by the data.
- **Array-scale data** (the fjdisp curve, the P refraction) cannot enter a
  per-cell inversion; they enter one separate array-column inversion with
  the same machinery.
- **Forward**: disba (Rayleigh phase and group, ellipticity peak within an
  octave of the measured one), as in the case study, behind a thin wrapper
  so the forward can be swapped (Section 4). `on_forward_error="reject"`.
- **Sampler**: plain chains (decided 2026-10-08 20:55 MDT: on the Kilauea prototype
  they matched corrected parallel tempering within sampling error at lower
  cost and with every chain's samples kept; corrected tempering stays an
  option), 4 to 8 chains per cell, a few times $10^5$ iterations,
  burn-in half, thinned saves; tuned on the prototype.

## 3. Outputs and checks

Per cell: the thinned ensemble (Zarr), and summaries on the depth axis of
the case study's volumes: mean, median, 5, 16, 84, 95 percentiles of
$V_s$; interface probability; P($V_s$ below a stated threshold or anomaly);
the posterior of the number of cells, of $V_p/V_s$ and of each error scale;
the misfit per data type. Volumes are assembled as in the case study.

Checks, each printed with the values compared:

- **Prior-only run** per cell type: the posterior with the likelihood off
  must return the prior (this also shows where the data move the posterior,
  the replacement for the sensitivity floor).
- **Convergence**: agreement between chains (split $\hat R$), acceptance
  rates per move type.
- **Synthetic block**: the case study's caldera blocks (+500 to $-1500$ m
  and $-500$ to $-1500$ m) through TDBayes; the question is whether depth
  below $-500$ m is resolved better than by the deterministic inversion.
- **Even and odd virtual sources**: posteriors from the two halves must
  agree within their spreads.
- **Against the deterministic model**: the posterior median against run3,
  cell by cell.
- **Fixed-seed regression** once the code is ported here.

## 4. Where the computation runs, and the gabbro route

**Wendian** (`/projects/cwp/Kilauea`), never the login node: a dedicated
environment under `/projects/cwp`, a Slurm job array over batches of cells
(one core per chain), intermediate files on `/localscratch`, one output per
cell, skip-existing guards for reruns. Estimated cost before tuning: about
2100 cells by 4 chains by $3\times10^5$ iterations at 1.5 ms (8 ms with
H/V) per forward, 1400 to 4000 core-hours; the prototype measures it.

**The engine** (decided 2026-10-08, `docs/adr/0001-tdbayes-engine.md`): TDBayes samples with BayesBay behind an engine interface; the first native work is the forward kernel; a native sampler follows when reproducibility, a 2D or 3D parametrization, checkpointing or cost requires it, validated against BayesBay.

**Into gabbro**, in order:

1. The prototype lives in the research repository (`REV2/c22_tdbayes/` in
   `aaronjgirard/Kilauea_ambient`) until the science settles.
2. A spec, `docs/specs/tdbayes-v1.md`: input table, priors, likelihood with
   the error scales, sampler settings, outputs, reference tests.
3. **The forward-model decision**, as an ADR, before any code lands here:
   (a) audit disba's provenance (it is BSD-3-Clause and describes itself as
   a port of routines whose own licence is not a standard open-source one)
   and approve it as an optional extra; or (b) a clean-room dispersion and
   ellipticity kernel from the published methods (Thomson-Haskell with
   Dunkin's delta matrix or the fast delta matrix of Buchen and Ben-Hador),
   tested against disba as a black box. Recommended: (a) for the science
   runs, (b) as the long-term tool.
4. BayesBay declared as an optional extra once upstream names the
   copyright holder of its licence (the condition in the dependency
   policy).
5. The tool: a `tool.toml` contract, the cell fan-out on the core's flow
   engine (`f.map` with the sbatch array executor), ensembles in Zarr v3,
   summaries as gabbro cubes, provenance headers per `CLEANROOM.md`.

## 5. Order of work

1. Environment on Wendian; one cell end to end; cost per forward and per
   iteration measured.
2. Prototype on three cells (caldera gap, south-west block, a dense station
   cell) and the array column: prior-only run, convergence, the error
   scales, against run3.
3. The synthetic caldera blocks through TDBayes.
4. The full Kilauea run; volumes and probability maps beside run3 and the
   two body-wave models (comparisons only).
5. The gabbro route of Section 4.

## Log

- 2026-10-08 13:40 MDT: plan written.
- 2026-10-08 14:04 MDT: engine decision recorded (ADR 0001 of this repository); Wendian environment built (`/projects/cwp/envs/tdbayes`, BayesBay 0.4.0, disba 0.7.0); first short prototype runs on three Kilauea cells: 0.6 ms per chain-iteration of sampler machinery, 1 ms forward for phase-only cells, 9.6 to 11.2 ms per chain-iteration with group and H/V; the hierarchical noise estimate checked against a known answer.
- 2026-10-08 14:21 MDT: `tdbayes` reserved on PyPI (0.0.0 placeholder, uploaded by the maintainer).
- 2026-10-08 16:34 MDT: two faults found in BayesBay 0.4.0 `ParallelTempering` (a burn-in of one swap round; a swap exponent divided by the first chain's temperature); TDBayes samples with the corrected subclass `FixedTempering` (ADR 0001 addendum); the Kilauea prototype runs before the fix are superseded.
- 2026-10-08 20:55 MDT: the maintainer's decisions after the corrected prototype: the floor lower bound and plain chains; the forward served by one call per column for all data types (identical predictions, checked); the H/V peak kept on 24 periods (fewer periods change the peak by up to 0.3 sigma at the 95th percentile at a dense cell, where the modelled peak jumps between two maxima, the likely cause of that cell's non-convergence, under test).
- 2026-10-09 01:48 MDT: the non-convergence of the Kilauea prototype has one cause: BayesBay 0.4.0 checks a position-dependent `UniformPrior` bound at each Voronoi nucleus only, so a layer whose nucleus lies deep carries a deep-bound $V_s$ up to the surface and a shallow slow layer reaches below the floor depths. Every unconverged plain-chain run checked had one or two chains trapped in a 'fast pocket' outside the bounds ($V_s$ 2.1 to 4.2 km/s at 120 m against an upper bound of 2.7), at the dense H/V cell and at 9 section cells, while tempering puts about 1 per cent of the posterior there; the H/V peak and the group data change the trap rate, not the mechanism. The prototype's `--column_bounds` holds each layer within the bounds over its depth range and rejects a proposal outside them; TDBayes should do the same, since the engine interface (ADR 0001) cannot rely on BayesBay's position bounds. Tests are running; the case study's `REV2/LOG.md` holds the numbers.

## References

- Bodin, T., Sambridge, M., Tkalčić, H., Arroucau, P., Gallagher, K. and
  Rawlinson, N. (2012). Transdimensional inversion of receiver functions and
  surface wave dispersion. J. Geophys. Res. 117, B02301.
- Buchen, P. W. and Ben-Hador, R. (1996). Free-mode surface-wave
  computations. Geophys. J. Int. 124, 869-887.
- Dunkin, J. W. (1965). Computation of modal solutions in layered, elastic
  media at high frequencies. Bull. Seismol. Soc. Am. 55, 335-358.
- Green, P. J. (1995). Reversible jump Markov chain Monte Carlo computation
  and Bayesian model determination. Biometrika 82, 711-732.
- Magrini, F., He, J. and Sambridge, M. BayesBay (software, BSD-2-Clause),
  and its Seismological Research Letters paper.
- Sambridge, M. (2014). A parallel tempering algorithm for probabilistic
  sampling and multimodal optimization. Geophys. J. Int. 196, 357-374.
