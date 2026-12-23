# Photo to Three.js module generator

Writes one Three.js module for each prompt photo through the competition witness. Entry point: `main.py` ->
`async generate(image, seed, witness) -> str | None`. The plan is `ACTIVE_PLAN` in `miner404/versions.py`, the per-prompt
limits are in `miner404/budget.py`.

One draft is rewritten round by round, and a round's result stays only when a check on two front views does not judge it
worse than what it replaces. The first round works on pose, silhouette and proportions, the second on materials and surface
patterns. After five whole rewrites (four for a large photo or a heavy module) the rounds become edits by a second model: each edit names line ranges of the current
module and replaces them, and it takes the credits that are left. The first edit finishes the biggest visible faults, the later ones go over
the photo part by part, the small parts too; when the second model has no room left, the first model makes one closing
edit. An edit reply stopped by the output limit still applies the
changes it finished, and an edit that breaks the module is retried without its failing parts. A small helper library
(`miner404/factory.js`) is put in front of every module, and the written code calls it.

The object keeps the pose it has in the photo (`miner404/angle.py`, `miner404/tiltpick.py`: renders and arithmetic compared
with the photo's outline). A module the renderer cannot finish is dropped and the round goes on with the previous one.

## Third-party code

See `NOTICE.md`.
