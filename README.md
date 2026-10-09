# gabbro-inversion

Updated 2026-10-09 13:21 MDT

The inversion sibling of [gabbro](https://github.com/gabbro-ca/gabbro):
Bayesian and deterministic inversion of the passive-seismic suite's
dispersion and H/V products, per ADR 0016 in the core repository's
`docs/adr/` (the package family) and ADR 0014 (the sibling layout: the
core pinned at a tag, the core the tooling's single home).

**Status:** not yet scaffolded with code. This tree holds the record of
the first inversion it will carry, so that it is not lost:

- `docs/case-studies/kilauea-2023-joint-inversion.md`: the joint
  shear-velocity inversion of the 2023 Kilauea summit array (2026-10-06
  to 10-08): the data vector, the objective and solver, the rule that
  picks the smoothing, the posterior, the gates, every failure and its
  repair, and what carries into this package.
- `docs/design/tdbayes-plan.md`: the plan for TDBayes.
- `docs/adr/0001-tdbayes-engine.md`: TDBayes samples with BayesBay behind an engine interface; native work starts with the forward kernel.

Planned contents: a deterministic tool built on that case study, and
**TDBayes** (PyPI name `tdbayes` reserved 2026-10-08), a trans-dimensional Bayesian inversion on BayesBay
(BSD-2-Clause, approved as an optional extra in the core's
`docs/design/dependency-policy.md`). The dispersion forward model needs a
provenance decision before any code lands (see the case study, Section 7).

The clean-room policy, the dependency policy and the provenance rules are
the core's (`CLEANROOM.md`, `docs/design/dependency-policy.md`); this
repository adds none of its own. Code is Apache-2.0 (`LICENSE`) and
documentation CC-BY-4.0 (`LICENSE-docs`); the copyright holder is the
gabbro authors, as in the core (its `AUTHORS` and ADR 0067), and
`REUSE.toml` records both for every file.
