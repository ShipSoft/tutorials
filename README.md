# SHiP software tutorials

Tutorials for the SHiP software and computing. General documentation is on
the [SHiP software documentation](https://shipsoft.github.io/Documentation/)
site. If you are new to SHiP, start with its
[onboarding page](https://shipsoft.github.io/Documentation/first-steps/).

## Contents

| Path | Format | Content |
| --- | --- | --- |
| [`sw_tutorial_Oct_2026/`](sw_tutorial_Oct_2026/README.md) | LaTeX booklet | Hands-on tutorial on the new SHiP software from October 2026. Part I covers git, pixi and CI with GitHub Actions; Part II runs one example through Geometry, the geometry and field services, the data model, aegir, sea-cucumber and Shannon. |
| [`analysis.md`](analysis.md) | Beamer slides (pandoc) | Analysis tutorial for [FairShip](https://shipsoft.github.io/Documentation/fairship/) from 2024: generating, reconstructing and analysing HNLs decaying to μπ. |

## Building

The booklet is built with LaTeX; see its
[README](sw_tutorial_Oct_2026/README.md) for the editions and targets:

```bash
make -C sw_tutorial_Oct_2026
```

The booklet workflow builds the participant edition on every pull request
that touches it and uploads `booklet.pdf` as a workflow artifact.

The slides need pandoc, tectonic and Graphviz (`dot`). Running `make` in the
top-level directory turns each Markdown file other than this README into
`<name>.slides.pdf`.
