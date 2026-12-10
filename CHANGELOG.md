# Changelog

All notable repository releases are documented here. The repository was named
AI4S Workbench up to v0.1.0 and is XORBIT from then on.

## [Unreleased]

- Renamed to **XORBIT** (eXaminable Orchestration of Receptor Binding,
  Interactions & Trajectories). The repository now holds only the molecular
  modeling plugin, at `plugins/xorbit` (was
  `plugins/molecular-modeling-workbench`). Plugin and marketplace name are now
  `xorbit`.
- Removed the Literature Workbench. It continues as XPOLAR in
  [Frankkk1912/ai4s-literature-workbench](https://github.com/Frankkk1912/ai4s-literature-workbench).
- Removed the standalone skills `scientific-infographic-onepager`,
  `western-blot-processor` and `workflow-skill-creator`. They remain in the
  v0.1.0 tag.
- The Windows preflight is now `scripts/Start-XORBIT.ps1` and writes
  `xorbit-onboarding-*` folders. The default WSL workspace is now
  `~/XORBIT-Projects`; pass `--workspace ~/AI4S-Workbench-Projects` to keep
  using an existing one.
- Development environment variables `AI4S_REPO_ROOT`, `AI4S_SKILLS_ROOT` and
  `AI4S_TEST_CACHE_DIR` are now `XORBIT_*`.

## [0.1.0] — 2026-08-09

First public release of AI4S Workbench.

- Includes the public Molecular Modeling Workbench and Literature Workbench
  plugins, plus public-safe reusable skills.
- Establishes repository-wide release metadata, cross-platform verification,
  and GitHub release archives.
- Root tags represent AI4S Workbench releases only; individual plugin versions
  are maintained in their own manifests and changelogs.
