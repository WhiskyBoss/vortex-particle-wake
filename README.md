# 渦粒子尾流模擬 Vortex Particle Wake

Discrete vortex method with vortex-blob shedding from a flat plate / wing
section, in a single self-contained `index.html` (zero external
dependencies, zh-Hant UI).

## Features
- Lumped-vortex plate model (bound vortex at c/4, no-penetration at 3c/4);
  each timestep sheds a trailing-edge vortex blob whose strength follows
  Kelvin's circulation theorem, so bound + wake (+ removed) circulation is
  conserved exactly.
- Regularised Biot–Savart induced velocities, viscous core spreading
  rc² = rc0² + 4ν·age, RK2 (midpoint) particle advection.
- Kelvin–Helmholtz shear-layer mode: perturbed vortex sheet with periodic
  images rolling up into cores.
- Particle cap (default 700) for O(N²) performance; oldest particles are
  removed with their circulation book-kept. Controls: mode/presets, angle of
  attack, dt, viscosity, core radius, cap, KH perturbation amplitude;
  play/pause/single-step/reset; live Cl(t) chart vs thin-airfoil 2πα.
  `window.__app` exposes `createSim` etc. for testing.

## Disclaimer
非營利教育用途。教學模型／示意：二維不可壓縮、無邊界層與前緣分離／失速
模型，大攻角結果不代表真實流場，不構成工程設計依據。
