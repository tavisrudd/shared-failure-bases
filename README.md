# Exact Profiles of Greedy Bases under Shared Failures

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25474850-blue.svg)](https://doi.org/10.5281/zenodo.25474850) · Originally published 2026-12-21 ([10.5281/zenodo.25474851](https://doi.org/10.5281/zenodo.25474851))

Tavis Rudd · December 2026

[Manuscript (PDF)](https://tavisrudd.github.io/shared-failure-bases/main.pdf) · [TeX source](main.tex)

## Overview

An edge rejected today may enter tomorrow if a failure removes the edges that blocked it. On four vertices a forest has at most three edges, yet seven different records can appear across the possible failures. Which combinations can occur under one common priority order?

## Abstract

Which edges must we keep to reproduce a greedy forest when a single failure can disable many edges? We study ordered lists of rational vectors with shared failure labels. Each type specifies mandatory labels and a capacity for the total number of labels on a copy. Subtract the failure budget from the size of the distinguished palette, replacing a negative result by zero. Suppose every capacity reaches this threshold. We characterize all simultaneous counts by type in the union of the surviving greedy bases. Polynomial interpolation assigns the selected copies to independent sets, and one common order realizes every such assignment. For a fixed failure budget, a grouped rank formula computes the maximum count in polynomial time. Lowering the minimum capacity by one can make optimization NP-hard. Already for three vertex colors and one failure, three forest scans evaluate a supplied order, while deciding whether some order reaches a prescribed count is NP-complete.

## Building the paper

With Nix and Make, run make check to check the statement records and reproduce the PDF. Use make update to refresh the PDF. See the [verification notes](verification/README.md).

## AI assistance

This project was developed with extensive assistance from OpenAI Codex and
Anthropic Claude. Under the author's direction, the systems assisted with
proof exploration, literature research, exact computation, verification,
and manuscript drafting and revision. The author checked the resulting
arguments, computations, code, and cited sources, reviewed and edited all
AI-assisted material, and assumes responsibility for all content.

## Citation

Tavis Rudd, *Exact Profiles of Greedy Bases under Shared Failures*, December 2026.

## License

Creative Commons Attribution 4.0 International. [License text](LICENSE)
