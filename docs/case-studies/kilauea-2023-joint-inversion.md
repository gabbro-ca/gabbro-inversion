# Case study: the joint shear-velocity inversion of the 2023 Kilauea summit array

Updated 2026-12-14 21:53 MST

Written 2026-10-08 by Aaron Girard (Colorado School of Mines), from the
work of 2026-10-06 to 2026-10-08 on the 2023 Kilauea nodal deployment.
This is the first inversion `gabbro-inversion` will carry, and the record
of how it was built, what failed, and what was learned, so that none of it
has to be rediscovered. The code itself lives in the private research
repository `aaronjgirard/Kilauea_ambient` (paths in the last section); it
is not copied here, and it enters this repository only through a port that
states its provenance under the core's `CLEANROOM.md`.

## 1. The problem

A 12 by 12 km summit array of 1812 three-component nodes recorded 23 days
of ambient noise (552 hourly windows, 2023-05-08 to 05-30; 497 kept). The
goal was one shear-velocity volume of the summit to the depth of the
reference P model (4 km below sea level), with $V_p/V_s$ as a free field,
inverted in one step from four measurement methods whose agreement was
measured first. Mapping magma storage was the purpose.

The process had four stages, each gated before the next was allowed to
read its products:

1. **Measurements**, each against a known reference: eikonal phase and
   group velocity maps; straight-ray path tomography of the eikonal pair
   traveltimes; array dispersion panels with the modes separated by f-k
   polygons before the transform; H/V site peaks; and refractions from
   in-line virtual-source gathers.
2. **Agreement**: the two phase-velocity methods compared cell by cell;
   a band enters a cell only where they agree within their spread, and the
   spread is the error carried.
3. **The inversion**: all cells at once, described in Section 3.
4. **Volumes and comparisons**: sections, maps, the robust anomaly, and
   comparisons with two independent body-wave models (comparisons only,
   never priors).

## 2. The data vector

One plain-text table, one row per datum:

```
f[Hz]  value  sigma_rel  type  mode  cell  [depth_m]
```

- `type` is one of `rayleigh_phase`, `rayleigh_group`, `hvsr_peak`,
  `s_refraction`, `p_refraction`; `mode` 0 (fundamental) or 1.
- `cell` is a cell id (`c<ix>_<iy>` on the 100 m map grid) or `array` for
  an array-scale datum.
- `value` is m/s, or Hz for `hvsr_peak`; `sigma_rel` is relative; a
  refraction carries its refractor depth in `depth_m`.
- A companion cell file gives `cell ix iy x_km y_km z_km`, with `z` the
  surface elevation the column hangs from.

The Kilauea vector held 43 609 rows over 2126 cells: tomography and
eikonal phase at 1711 station cells, tomography phase only at 415 cells
in the station gap over the caldera, group velocity, 1039 H/V peaks, and
eight array rows (the fjdisp fundamental at 0.23 to 0.47 Hz and one P
refraction). Rows that are medians of data already in the cells (an
array table of the eikonal maps, a type median of the H/V peaks) were
left out of the array rows, since they count the same data twice.

The agreement rule (Stage 2): at a station and band, admit the
tomography phase where
$|c_{\rm tomo}/c_{\rm eik} - 1| \le \sqrt{\sigma_e^2 + \sigma_t^2}$, with
$\sigma_e = \max(0.05, s/\sqrt{n})$ the eikonal cell error and
$\sigma_t$ the tomography band error; carry
$\max(0.05, |c_{\rm tomo} - c_{\rm eik}|/\bar c)$ as the error. A
cell value of zero with enough sources is a readout gap, not a datum, and
the reader refuses any non-positive value or sigma (the residual is in
the log).

## 3. The inversion

### 3.1 Parametrization

- Unknowns per cell: $\ln V_s$ and $\ln(V_p/V_s)$ in each of $n_l = 22$
  layers. Layers are 30, 40, 50, 60, 80, 100, 120, 150, 180, 220, 250,
  270, 300, 350, 400, 400 m to 3 km, then 400 m layers, over a half
  space.
- `hang_abs`: layers hang from each cell's surface and the last finite
  layer is stretched so the half space tops at a fixed absolute elevation
  ($-4$ km). The cell surface must be the topography of the cell
  (Kilauea first used the mean elevation of the nearest stations for the
  gap cells, which hung 196 of them more than 50 m and up to 272 m too
  high; the DEM mean over the cell is the rule now).
- Density from Gardner's rule, $\rho = 0.31\,V_p^{0.25}$ ($V_p$ in m/s).
- Bounds: $V_s$ 0.15 to 5.0 km/s, $V_p/V_s$ 1.5 to 2.6. A 4.0 km/s
  ceiling held one unknown per cell at the bound and broke the line
  search; 5.0 does not bind.
- A cell with fewer than two dispersion rows is dropped: on its own it
  leaves the null space of the vertical second difference free (Section
  5, fault 1).

### 3.2 Objective

$$\Phi(m) = \|r(m)\|^2 + \beta_{\rm lat}\,\|L_{\rm lat} m\|^2 + \beta_{\rm ver}\,\|L_{\rm ver} m\|^2 + \sum_k \alpha_\kappa\,(\ln\kappa_k - \ln\kappa_0)^2 ,$$

with $r_i = (\ln d_i - \ln g_i(m))/\sigma_i$.

- $L_{\rm lat}$ is the graph Laplacian across cells within 2.5 cells
  (250 m) on the same layer, normalized as the deviation from the
  neighbour mean, Neumann at the edges; $L_{\rm ver}$ the second
  difference down each column, for both fields.
- $\kappa = V_p/V_s$, pulled toward $\kappa_0 = 1.8$ with $\alpha_\kappa = 3$
  (chosen from the size of the $V_p/V_s$ contrasts in an independent
  body-wave model: 0.04 to 0.10 in the log over 1 to 2 km; a weight of
  30 halved a contrast of that size on a synthetic). No damping toward a
  reference column anywhere; the start is a column fitted to the array
  data, in every cell.

### 3.3 Forward

- Rayleigh phase and group velocity of the fundamental (and mode 1 when
  asked) per cell column by disba (Luu, BSD-3-Clause, a Python
  implementation of the surface-wave routines of Herrmann's Computer
  Programs in Seismology). About 1.5 ms per cell for 24 rows.
- The H/V datum is the frequency of the Rayleigh ellipticity maximum,
  parabolic in log frequency, **searched within an octave of the measured
  peak** (24 points). On a fixed 0.2 to 3 Hz grid the peak jumps between
  maxima of nearby models, and the finite-difference Jacobian is then
  meaningless. About 8 ms per cell with H/V.
- A refraction datum is the thickness-weighted mean $V_s$ (S) or $V_p$ (P)
  over the layer holding the refractor depth and one layer either side.
- An array row is predicted as the mean over cells of each cell's
  prediction (cells whose forward fails left out of that row's mean).

### 3.4 Solver

- Gauss-Newton on all cells at once (92 752 unknowns for 2108 cells).
  The Jacobian is computed per cell by finite differences (step 0.02 in
  the log) in a process pool and assembled block diagonal and sparse.
- **Array rows are a low-rank term.** Their Jacobian rows are dense
  across all cells; forming $J^{\rm T}J$ with them gives a dense normal
  matrix (690 million entries at 600 cells, about 70 GB at full scale).
  They are kept as $U^{\rm T}U$ ($U$ of rank 8) applied inside the
  conjugate-gradient operator and added only to the diagonal cell blocks
  of the preconditioner and the posterior.
- The normal system is solved by conjugate gradients with a block-Jacobi
  preconditioner (the inverse of each cell's 44 by 44 block, with a small
  floor). About 3 s per solve at full scale.
- Each step is projected off active bounds, capped at 0.3 in the log,
  and halved up to six times until the objective falls; when the halvings
  fail, a Levenberg-Marquardt retry adds $\lambda\,{\rm diag}(A)$,
  $\lambda = 10^{-2}$ then times ten, up to three times.
- A datum whose forward fails at the start of an iteration is out of play
  for that iteration and counted; a finite-difference column that makes a
  datum fail gives it no derivative. Charging a failed forward a constant
  residual made the objective discontinuous and stalled rungs.
- Convergence: the objective falls by less than 0.2 per cent in an
  iteration with an uncapped step, at most 12 iterations per rung.

### 3.5 Choosing the two smoothing weights

- A ladder of 0.3, 1, 3, 10, 30, 100, 300, scanned first on the diagonal
  ($\beta_{\rm lat} = \beta_{\rm ver}$), then laterally at the picked
  vertical, then vertically at the picked lateral.
- Each scan runs **from the smoothest rung down**, each rung warm-started
  from the previous one; every rung is checkpointed.
- The discrepancy rule: the smoothest rung within 10 per cent of the best
  misfit on the scan. A pick at either end of the ladder is refused. When
  a scan is flat, the incoming weight is kept (`keep`); the L-curve corner
  fallback of the column code failed an even-odd synthetic gate because
  the corner of a flat curve moves by two decades between noise
  realizations.
- A companion run at the picked weights divided by ten (the rough end) is
  carried beside the pick; a feature in both is the data's.
- At Kilauea both weights came out at 30; the lateral scan was flat (misfit
  1.109 to 1.138), so lateral roughness is a convention there.

### 3.6 Uncertainty and sensitivity

- Posterior standard deviation from the normal matrix: block-Jacobi (the
  diagonal of each cell block's inverse; biased low, 0.57 to 0.79 of the
  exact value on a synthetic) and Hutchinson probes (Rademacher vectors
  through the CG solve; unbiased, noisy per cell; 64 to 256 probes).
  Hutchinson is the one to carry; it runs last, after the model is saved.
- Sensitivity per cell and layer: the column norm of the weighted
  Jacobian. The floor of 5 means a 20 per cent change of that layer in
  that cell moves the cell's data by one standard error. It is a
  single-cell statement: a large body is recovered well below it (Section
  4).

## 4. Gates

Every check compares values against a reference and prints both; an empty
comparison is a failure.

| gate | what is compared | Kilauea result |
|---|---|---|
| path | the model from the start column at the picked weights against the ladder model | correlation 0.89 to 1.00, 83 to 99 per cent of cells within 5 per cent |
| split | inversions of the even and the odd virtual sources | 0.95 to 0.98 |
| shift | the eikonal passes with the reference curve times 1.10 against the anchor | 0.72 to 0.98 |
| weight | $\alpha_\kappa$ 30 against 3 | $V_s$ within 1 to 2 per cent; $V_p/V_s$ down 2 to 5 per cent at equal misfit (not resolved below sea level) |
| beta | the companion at weight/10 | 0.84 to 0.96; amplitudes move about 7 per cent below sea level |
| block | a 20 per cent slow block within 1.3 km of the caldera source, synthetic data with noise, inverted as the real data | full amplitude from sea level to $-500$ m, 0.81 at $-1000$, 0.58 at $-1500$; no lateral leakage beyond 200 m; a block placed at $-500$ to $-1500$ m returns at 0.6, smeared from sea level down: depth below $-500$ m not resolved; recovery does not follow the per-cell floor |
| forward | independent models run forward through the same data, after the code's own forward reproduces the stored predictions ($1.5\times10^{-7}$) | a body-wave $V_s$ 17 to 29 per cent too slow; a $V_p/1.75$ 4 to 12 per cent too slow; the inversion within 5 per cent |

The gate runs that compare data sets (shift, split) must start from the
same column with the same rule, so that the comparison is between data
and not between continuation paths. A companion data vector without the
caldera cells gives the caldera no amplitude test; that has to be stated
on the product (a third hatching).

## 5. What failed, and why it matters for the port

The first full-scale run timed out after 2 h 45 min in the posterior with
nothing saved. Its seven faults, all repaired:

1. **Singular normal matrix.** Six isolated cells with one H/V datum each:
   the vertical second difference leaves a constant and a linear trend
   free per column, one datum pins one of the two. SuperLU reported an
   exactly singular factor.
2. **A posterior that cannot converge.** Hutchinson probes have components
   in that null space; CG ran to its limit on every probe.
3. **Array rows silently dropped.** Rows were attached to cells by id and
   no cell is named `array`; the P datum and the fjdisp curve never
   reached the volume, and $V_p/V_s$ sat at its prior. The log said
   "with a P datum 0" and nobody read it.
4. **A ladder that recorded iteration count.** Four fixed iterations per
   rung, scanned rough to smooth with a warm start: the misfit fell with
   the smoothing weight because later rungs had more iterations behind
   them.
5. **Frozen rungs.** Identical misfit and roughness to the last digit at
   two weights: no step accepted (cause: failed forwards charged a
   constant).
6. **No checkpoint**, and a posterior outside the time budget.
7. **Worker scaling unverified.** "1 cores visible" in the log was GNU
   `nproc` honouring `OMP_NUM_THREADS=1`; the job's CPU accounting was
   lost on timeout.

Later in the work: the dense $J^{\rm T}J$ of the first array-row
implementation (above); a zero phase value in one companion table that
made the objective infinite; a stale figure copied before a data
decision changed; a test that wrote its own start column because the
real one was not on the machine (now refused unless asked for).

The general lessons, for any implementation here:

- **A check that cannot tell "identical" from "both absent" manufactures
  confidence.** Print the values compared; refuse an empty comparison.
- **Read the counts in the log** (rows per type, cells with each datum,
  data out of play per iteration, iterations per rung). Fault 3 was in
  the log.
- **Save before the expensive diagnostic**, and checkpoint every rung.
- **A selection rule on a flat curve is not a selection.** Refuse it and
  say so; carry the rough companion.
- **Display is not resolution.** Flat layers interpolated in depth look
  smooth and resolved; mark the floor and state what the block test says.

## 6. What the Kilauea volume shows (for context)

The lateral $V_s$ pattern passes every gate. A slow column under the
caldera, 13 to 35 per cent below the array median after correction for
recovery, is a feature of the data from sea level to about $-1000$ m,
under the low-$V_p$ body of the reference P model; its deepening below
$-1500$ m is the vertical smoothing. $V_p/V_s$ below sea level is not
resolved. The surface-wave data reject an independent body-wave $V_s$
that is 17 to 29 per cent slower, except in the caldera gap where the
data are weak.

## 7. What carries into gabbro-inversion

- **A deterministic tool** with the objective, solver, ladder rule,
  posterior and gates of Sections 3 and 4, reading the table of Section 2
  and writing gabbro cubes (model, posterior, sensitivity) per field.
- **TDBayes**, the trans-dimensional Bayesian counterpart (working name;
  no tool of that name was found on PyPI or GitHub on 2026-10-08), on
  BayesBay (BSD-2-Clause, approved as an optional extra in the core's
  `docs/design/dependency-policy.md`, pending a named copyright holder):
  per-cell layering with a variable number of layers, a hierarchical
  error scale per data type, and the same table as input. It answers the
  two things the deterministic inversion cannot: depth resolution as an
  interface probability rather than a smoothing convention, and error
  floors estimated rather than imposed.
- **The forward model needs a provenance decision first.** disba is
  BSD-3-Clause but describes itself as a port of routines whose own
  licence is not a standard open-source one; either audit it (as the core
  audited SU and SeaSeis) or write a clean-room dispersion and ellipticity
  kernel from the published methods and test it against disba as a black
  box.
- **The gates as tests**: the block test, the split and path gates, a
  prior-only run (for TDBayes), and a fixed-seed regression against the
  Kilauea outputs.

## 8. Where the Kilauea code and records are

The nodal deployment's records are deposited as FDSN networks 6F
(Denlinger et al., 2023) and 8M (Bennington et al., 2023, which DataCite
lists as available from 2028-01-21).

In `aaronjgirard/Kilauea_ambient` (mirrored on Wendian under
`/projects/cwp/Kilauea`):

- `REV2/c17_joint/invert_volume.py` (the inversion; `invert_volume_run1.py`
  is the version that failed), `c17_gates.py`, `run2/`, `run3/` (parameter
  files, Slurm scripts).
- `REV2/c16_agree/c16_agree.py` (the agreement rule and the data vector).
- `REV2/c20_block/` (the block test), `REV2/c19_forward/` (the forward
  test of external models), `REV2/c18_volumes/` and `REV2/c21_sections/`
  (volumes, sections, the three-model comparison).
- `report/C17_JOINT_DESIGN_2026-10-07.md` (design and every addendum,
  including the failure analysis), `report/C16_AGREE`, `C18_VOLUMES`,
  `C19_FORWARD`, `C20_BLOCK` (all 2026-10-07), `report/JOINT_RUN_2026-10-07.md`,
  `report/BRIEF_2026-10-07.pdf`, and `REV2/LOG.md` (the run record).

## References

- Bennington, N., Denlinger, R., Lin, G., Roecker, S. and O'Connell, D.
  (2023). Kil_Act_HVOnodes [data set]. International Federation of
  Digital Seismograph Networks, network 8M, doi:10.7914/fnv9-9r38
  (available from 2028-01-21).
- Bodin, T., Sambridge, M., Tkalčić, H., Arroucau, P., Gallagher, K. and
  Rawlinson, N. (2012). Transdimensional inversion of receiver functions
  and surface wave dispersion. J. Geophys. Res. 117, B02301.
- Denlinger, R., Lin, G., Haney, M., Roecker, S., Bennington, N.,
  Flinders, A., O'Connell, D. and Vinarski, E. (2023). Active and passive
  seismic interferometry of Kilauea volcano [data set]. International
  Federation of Digital Seismograph Networks, network 6F,
  doi:10.7914/gqdb-hs97.
- Dunkin, J. W. (1965). Computation of modal solutions in layered, elastic
  media at high frequencies. Bull. Seismol. Soc. Am. 55, 335-358.
- Gardner, G. H. F., Gardner, L. W. and Gregory, A. R. (1974). Formation
  velocity and density: the diagnostic basics for stratigraphic traps.
  Geophysics 39, 770-780.
- Green, P. J. (1995). Reversible jump Markov chain Monte Carlo
  computation and Bayesian model determination. Biometrika 82, 711-732.
- Hansen, P. C. (1992). Analysis of discrete ill-posed problems by means
  of the L-curve. SIAM Rev. 34, 561-580.
- Hutchinson, M. F. (1990). A stochastic estimator of the trace of the
  influence matrix for Laplacian smoothing splines. Commun. Stat. Simul.
  Comput. 19, 433-450.
- Luu, K. disba: numba-accelerated computation of surface wave dispersion
  (software, BSD-3-Clause).
- Magrini, F., He, J. and Sambridge, M. BayesBay (software, BSD-2-Clause,
  `github.com/fmagrini/bayes-bay`), and its Seismological Research Letters
  paper.
- Marquardt, D. W. (1963). An algorithm for least-squares estimation of
  nonlinear parameters. J. Soc. Ind. Appl. Math. 11, 431-441.
- O'Connell, D. R. H. and Girard, A. J. (2026). 2023 Kilauea
  horizontal-component signal/noise assessment of a large three-component
  nodal array. Seismica 5(2), doi:10.26443/seismica.v5i2.3013.
