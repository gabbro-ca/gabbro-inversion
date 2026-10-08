# Provenance log

Updated 2026-10-08 13:16 MDT

Running record of every external source consulted, per file, in the
format of the core's `PROVENANCE.md`.

### docs/case-studies/kilauea-2023-joint-inversion.md
- source:      the author's own research code and notes in
               `aaronjgirard/Kilauea_ambient` (REV2 streams c16 to c21 and
               the reports of 2026-10-07); published papers cited in the
               document's references
- consulted:   2026-10-08
- by:          aaronjgirard
- what:        description, in our own words, of the inversion built and
               run on the 2023 Kilauea data: data format, objective,
               solver, smoothing-weight rule, posterior, gates, failures
- copied?:     no. No code is copied; the forward model used there
               (disba, BSD-3-Clause) is named as a dependency of the
               research code only, with its provenance question recorded
               in Section 7.
