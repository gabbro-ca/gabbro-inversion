# TDBayes: plan

Updated 2026-10-14 06:57 MDT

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

## 6. Love waves from the horizontal components (proposed)

Written 2026-10-14. Nothing in this section is decided; each item is a
proposal for the maintainer. The Kilauea data vector holds Rayleigh and
H/V rows only, so the shear velocity it constrains is $V_{SV}$. Love
waves from the horizontal components add a second polarization, and with
it radial anisotropy, which bears directly on magma mapping.

### 6.1 Measurement

- **Band and stations.** O'Connell and Girard (2026) find strong
  volcanic-tremor noise on the horizontals at 1 to 5 Hz and select 1099
  nodes as usable for interferometry below 1.2 Hz. Love measurements
  start from that subset and band. Whether the transverse correlations
  hold up at the low end of the band, where the depth question of
  Section 1 lies, is the first thing to measure.
- **Correlations.** The horizontal correlation tensor is rotated to
  transverse-transverse (TT) per pair (Lin, Moschetti and Ritzwoller,
  2008), and the TT gathers go through the same eikonal, tomography and
  f-k steps as the Rayleigh data. At Valhall (Tomar et al., 2017), a dense
  array of 2320 sensors, Love waves were weaker than Scholte waves; the
  correlations of groups of four nearby sensors were stacked before
  tomography, and Love overtones were picked from f-k panels.
- **Rayleigh leakage, two routes.** Rayleigh energy appears on the
  transverse component, and above about 0.1 Hz the two phase velocities
  can merge in a dispersion panel (Xu et al., 2016). Node misorientation
  leaks Rayleigh into TT as well; O'Connell and Girard (2026) do not
  assess orientation. Orientations can be estimated from the correlations
  themselves, by matching the radial-vertical correlation to the
  phase-shifted vertical-vertical correlation (Zha, Webb and Menke, 2013;
  9.6° rms against teleseismic estimates on ocean-bottom instruments).
  The f-k mode separation of the Rayleigh data is applied to the TT
  gathers, so that the `mode` column is a measurement and not an
  assumption.

### 6.2 Data vector

- Two new `type` values, `love_phase` and `love_group`, with `mode` as for
  Rayleigh. Each is its own BayesBay `Target` with its own error scale, as
  in Section 2. BayesBay's Rayleigh and Love tutorial sets up the two
  targets this way with disba (isotropic, one noise parameter per target).
- The reader's counts per type and per cell (case study, Section 5) are
  extended to the Love rows.

### 6.3 Parametrization

- **Radial anisotropy** $\xi = (V_{SH}/V_{SV})^2$ as a second field
  beside $V_s$ (the Voigt average). Gao and Lekić (2018) recommend a
  parametrization of $\xi$ independent of the $V_s$ partition (in BayesBay,
  its own `Voronoi1D` parameter space), and show that $V_p$ and density
  trade off with $\xi$; scaling $V_p$ and density reduces the trade-off,
  but a wrong fixed $V_p/V_s$ biases $\xi$. Their synthetic tests use a
  uniform prior on $\xi$ of 0.81 to 1.21.
- **The conflict with a free $V_p/V_s$.** Rayleigh waves depend on $V_p$
  and Love waves do not, so a Love-Rayleigh misfit can be absorbed by
  either $\xi$ or $V_p/V_s$. Since $V_p/V_s$ is not resolved below sea
  level (case study, Section 4, weight gate), freeing $\xi$ likely means
  fixing or scaling $V_p/V_s$ there. **(decision pending)** The joint
  posterior of $\xi$ and $V_p/V_s$ is reported either way, so the
  trade-off is shown rather than assumed away.
- **Why it matters for the outputs.** At Piton de la Fournaise, a
  basaltic shield, Love and Rayleigh data from noise give positive radial
  anisotropy above sea level (stacked lava flows) and negative anisotropy
  below (dikes) (Mordret et al., 2015). Under Yellowstone and Long Valley,
  $V_{SH}$ exceeds $V_{SV}$ by about 8 to 12 per cent, interpreted as sill
  complexes, and ignoring the anisotropy shifts $V_s$ by up to 0.15 km/s
  and the melt estimate with it (Jiang et al., 2018). A probability of
  $V_s$ below a threshold (Section 3) computed from Rayleigh data alone is
  therefore a statement about $V_{SV}$; with Love data it is stated for
  the Voigt average, with $\xi$ beside it.

### 6.4 Forward

- disba computes Love phase and group velocity, eigenfunctions and
  sensitivity kernels (`wave="love"`), for isotropic layers (thickness,
  $V_p$, $V_s$, density). The common shortcut, used by Tomar et al. (2017),
  passes $V_{SH}$ to the Love computation and $V_{SV}$ to the Rayleigh one.
- Strictly, Love waves in a vertically transverse isotropic medium depend
  on both moduli,
  $\frac{d}{dz}\left(L\,\frac{dl}{dz}\right) = (k^2 N - \rho\omega^2)\,l$,
  with $N = \rho V_{SH}^2$ and $L = \rho V_{SV}^2$; the shortcut drops the
  dependence on $L$.
- **The clean-room route** (Section 4, item 3; ADR 0001, decision 3). A
  Love kernel is the simpler half of the native forward: SH motion only,
  2 by 2 layer matrices, no delta matrix, and it can carry $L$ and $N$
  from the start. Group velocity and analytic partial derivatives follow
  from energy integrals of the eigenfunction, which would also replace the
  finite-difference Jacobian for Love rows in the deterministic tool. The
  Love-wave attenuation of Liu, Zhou and Yue (2026, their equation 1) is
  the same integrand weighted by $Q_\beta^{-1}$, so Love $Q$ is one more
  integral if it is ever wanted. The kernel is tested against disba
  (`wave="love"`) as a black box.

### 6.5 Lower priority: H/V

The horizontals already carry Love energy into the H/V spectra, and the
H/V forward (case study, Section 3.3) models only the Rayleigh ellipticity
peak. A diffuse-field forward (Sánchez-Sesma et al., 2011) includes
Rayleigh, Love and body waves. TDBayes uses only the peak frequency, so
this is deferred.

### 6.6 Order of work

1. TT correlations on the 1099-node subset; orientation check; f-k panels
   of the TT gathers against the Rayleigh panels.
2. Love phase and group maps through the eikonal and tomography steps;
   agreement rule as for Rayleigh.
3. The prototype cells of Section 5 rerun with Love rows, isotropic first:
   a Love-Rayleigh misfit that the isotropic model cannot fit is the
   evidence for $\xi$, as in Jiang et al. (2018).
4. $\xi$ added, with the $V_p/V_s$ decision of Section 6.3; prior-only
   run, synthetic anisotropic columns, then Kilauea.

## Log

- 2026-10-08 13:40 MDT: plan written.
- 2026-10-08 14:04 MDT: engine decision recorded (ADR 0001 of this repository); Wendian environment built (`/projects/cwp/envs/tdbayes`, BayesBay 0.4.0, disba 0.7.0); first short prototype runs on three Kilauea cells: 0.6 ms per chain-iteration of sampler machinery, 1 ms forward for phase-only cells, 9.6 to 11.2 ms per chain-iteration with group and H/V; the hierarchical noise estimate checked against a known answer.
- 2026-10-08 14:21 MDT: `tdbayes` reserved on PyPI (0.0.0 placeholder, uploaded by the maintainer).
- 2026-10-08 16:34 MDT: two faults found in BayesBay 0.4.0 `ParallelTempering` (a burn-in of one swap round; a swap exponent divided by the first chain's temperature); TDBayes samples with the corrected subclass `FixedTempering` (ADR 0001 addendum); the Kilauea prototype runs before the fix are superseded.
- 2026-10-08 20:55 MDT: the maintainer's decisions after the corrected prototype: the floor lower bound and plain chains; the forward served by one call per column for all data types (identical predictions, checked); the H/V peak kept on 24 periods (fewer periods change the peak by up to 0.3 sigma at the 95th percentile at a dense cell, where the modelled peak jumps between two maxima, the likely cause of that cell's non-convergence, under test).
- 2026-10-09 01:48 MDT: the non-convergence of the Kilauea prototype has one cause: BayesBay 0.4.0 checks a position-dependent `UniformPrior` bound at each Voronoi nucleus only, so a layer whose nucleus lies deep carries a deep-bound $V_s$ up to the surface and a shallow slow layer reaches below the floor depths. Every unconverged plain-chain run checked had one or two chains trapped in a 'fast pocket' outside the bounds ($V_s$ 2.1 to 4.2 km/s at 120 m against an upper bound of 2.7), at the dense H/V cell and at 9 section cells, while tempering puts about 1 per cent of the posterior there; the H/V peak and the group data change the trap rate, not the mechanism. The prototype's `--column_bounds` holds each layer within the bounds over its depth range and rejects a proposal outside them; TDBayes should do the same, since the engine interface (ADR 0001) cannot rely on BayesBay's position bounds. Tests are running; the case study's `REV2/LOG.md` holds the numbers.
- 2026-10-14 06:57 MDT: Section 6 added: a proposal for Love waves from the horizontal components (measurement, data types, radial anisotropy and its conflict with a free $V_p/V_s$, the Love forward kernel). Nothing in it is decided.

## References

- Bodin, T., Sambridge, M., Tkalčić, H., Arroucau, P., Gallagher, K. and
  Rawlinson, N. (2012). Transdimensional inversion of receiver functions and
  surface wave dispersion. J. Geophys. Res. 117, B02301.
- Buchen, P. W. and Ben-Hador, R. (1996). Free-mode surface-wave
  computations. Geophys. J. Int. 124, 869-887.
- Dunkin, J. W. (1965). Computation of modal solutions in layered, elastic
  media at high frequencies. Bull. Seismol. Soc. Am. 55, 335-358.
- Gao, C. and Lekić, V. (2018). Consequences of parametrization choices
  in surface wave inversion: insights from transdimensional Bayesian
  methods. Geophys. J. Int. 215, 1037-1063, doi:10.1093/gji/ggy310.
- Green, P. J. (1995). Reversible jump Markov chain Monte Carlo computation
  and Bayesian model determination. Biometrika 82, 711-732.
- Jiang, C., Schmandt, B., Farrell, J., Lin, F.-C. and Ward, K. M.
  (2018). Seismically anisotropic magma reservoirs underlying silicic
  calderas. Geology 46, 727-730, doi:10.1130/G45104.1.
- Lin, F.-C., Moschetti, M. P. and Ritzwoller, M. H. (2008). Surface wave
  tomography of the western United States from ambient seismic noise:
  Rayleigh and Love wave phase velocity maps. Geophys. J. Int.,
  doi:10.1111/j.1365-246X.2008.03720.x.
- Liu, W., Zhou, Y. and Yue, H. (2026). Fault damage zones Q value
  determination from spectra decay analysis and its application to the
  2019 Ridgecrest aftershock sequence. Seismol. Res. Lett.,
  doi:10.1785/0220250403.
- Magrini, F., He, J. and Sambridge, M. BayesBay (software, BSD-2-Clause),
  and its Seismological Research Letters paper.
- Mordret, A., Landès, M., Rivet, D. and Shapiro, N. M. (2015).
  Three-dimensional shear velocity anisotropic model of Piton de la
  Fournaise Volcano (La Réunion Island) from ambient seismic noise.
  J. Geophys. Res. Solid Earth 120, 406-427, doi:10.1002/2014JB011654.
- O'Connell, D. R. H. and Girard, A. J. (2026). 2023 Kilauea
  horizontal-component signal/noise assessment of a large three-component
  nodal array. Seismica 5(2), doi:10.26443/seismica.v5i2.3013.
- Sambridge, M. (2014). A parallel tempering algorithm for probabilistic
  sampling and multimodal optimization. Geophys. J. Int. 196, 357-374.
- Sánchez-Sesma, F. J. et al. (2011). A theory for microtremor H/V
  spectral ratio: application for a layered medium. Geophys. J. Int. 186,
  221-225, doi:10.1111/j.1365-246X.2011.05064.x.
- Tomar, G., Shapiro, N. M., Mordret, A., Singh, S. C. and Montagner,
  J.-P. (2017). Radial anisotropy in Valhall: ambient noise-based studies
  of Scholte and Love waves. Geophys. J. Int., doi:10.1093/gji/ggw480.
- Xu, Z., Xia, J., Luo, Y. et al. (2016). Potential misidentification of
  Love-wave phase velocity based on three-component ambient seismic
  noise. Pure Appl. Geophys. 173, 1115-1124,
  doi:10.1007/s00024-015-1160-4.
- Zha, Y., Webb, S. C. and Menke, W. (2013). Determining the orientations
  of ocean bottom seismometers using ambient noise correlation. Geophys.
  Res. Lett. 40, doi:10.1002/grl.50698.
