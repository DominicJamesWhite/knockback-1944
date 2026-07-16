# Knockback 1944

A WWII operational-command game bringing the AI concepts of *Command Ops 2* — hierarchical command, order delay, per-echelon belief stores, suppression and cohesion — to the [Recoil engine](https://github.com/beyond-all-reason/RecoilEngine), with every soldier individually simulated and rendered, using [Spring: 1944](https://github.com/spring1944/spring1944) assets.

**The core idea:** you don't have a camera, you have a *chair*. The player occupies a command node anywhere in a divisional hierarchy; what they see — minimap and 3D world alike — is only what that node actually knows, assembled with delay and error from subordinate reports over radio and runner.

## Status

Design phase. See **[GDD.md](GDD.md)** — draft v0.2, all initial design questions resolved (with reasoning recorded inline).

Next milestones (GDD §12):
1. **Calibration prototype** (§8.5): prove the abstract combat resolver matches concrete engine combat, and that hydration at the sim-LOD seam is invisible.
2. **Map-tech spike** (§3): validate a ~20 km map under load.
3. **Vertical slice**: one reinforced platoon per side, full chair principle, comms latency, suppression/cohesion.

## Platform note

Recoil ships Linux/Windows binaries only; macOS support is experimental and non-functional for rendering as of mid-2026. Development targets Windows/Linux.
