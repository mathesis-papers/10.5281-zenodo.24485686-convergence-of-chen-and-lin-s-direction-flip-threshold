# Convergence of Chen and Lin's direction-flip threshold

**Authors:** Haobo Ma, Wenlin Zhang

We answer Chen and Lin's Question 6.1 in Section 6 of Oriented Paths with Few Direction Flips Are Tournament Anti-Sidorenko (arXiv:2609.14655v1) affirmatively: their strict flip threshold divided by path length converges, by reflection and amplification of any finite counterexample followed by bounded padding in the same tournament. The limit is the infimum of the normalized flip counts, with one extra flip, of all non-anti-Sidorenko paths. A finite witness gives an explicit eventual upper bound; combined with Chen and Lin's lower bound, this yields a limit between 1/1665 and 9/19. Its exact value remains undetermined.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24485687](https://doi.org/10.5281/zenodo.24485687)
- Concept DOI: [https://doi.org/10.5281/zenodo.24485686](https://doi.org/10.5281/zenodo.24485686)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [chen-lin-direction-flip-threshold-limit](https://mathesis-omega-research.apps.chrono-ai.fun/papers/chen-lin-direction-flip-threshold-limit?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Convergence of Chen and Lin's direction-flip threshold. Mathesis, version 2. https://doi.org/10.5281/zenodo.24485687

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81968a52b83b3d79d4db8e60c34e05d953675dc0/D5/S3/Combinatorics/ExtremalDensity/ChenLinFlipLimit.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81968a52b83b3d79d4db8e60c34e05d953675dc0/D5/S3/Combinatorics/ExtremalDensity/ChenLinFlipLimit.lean) | No public receipt |
| Lemma (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81968a52b83b3d79d4db8e60c34e05d953675dc0/D5/S3/Combinatorics/ExtremalDensity/ChenLinFlipLimit.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81968a52b83b3d79d4db8e60c34e05d953675dc0/D5/S3/Combinatorics/ExtremalDensity/ChenLinFlipLimit.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
