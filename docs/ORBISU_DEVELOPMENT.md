# OrbisU development tracker

This file tracks work on the `optimize/ps4-memory-stability` branch. It distinguishes inspected facts from implemented and tested changes.

## Scope agreed

- Profiles isolate **game save data only**.
- Graphics, controls, emulator settings, library paths, shader/pipeline caches and other shared app data remain global.
- Existing Crema data must remain recoverable during migration.
- The original Crema/Cemu contributors and license notices must be retained.

## Verified repository findings

- Cemu Wii U save data is stored below `mlc01/usr/save`.
- Crema save states are currently stored below `/data/Crema/savestates/<title-id>/`.
- The PS4 patch sets the current data root to `/data/Crema`.
- The current runtime uses a main dlmalloc heap, optional direct-memory overflow heap, and per-thread arenas. Increasing heap sizes blindly could reduce memory available to Piglet/Mesa and Sony shader compilation.
- Cemu's source tree is supplied externally to the build scripts; this repository contains the PS4 integration patch rather than the complete Cemu source tree.

## Milestones

- [x] Confirm the OrbisU fork and create an isolated development branch.
- [x] Inspect the current save-data paths and PS4 heap allocation strategy.
- [x] Record the agreed profile scope: save data only; settings remain shared.
- [ ] Trace every save/load path, including Cemu MLC access, save states, and online/title staging.
- [ ] Design profile storage and a safe one-time migration of existing Crema saves.
- [ ] Implement profile selection and save-data routing without changing shared settings or caches.
- [ ] Add validation for profile switching, missing profiles, interrupted migration, and legacy saves.
- [ ] Instrument memory allocation/failure data before changing heap sizing or shader concurrency.
- [ ] Build on the PS4 toolchain and test on hardware.
- [ ] Rename the app to OrbisU while preserving credits, license notices, and upgrade/migration guidance.

## Current status

**No runtime behavior has been changed yet.** The initial work in this branch is repository inspection and this tracker. Profile routing is not considered implemented until all save paths have been traced and the changes have been built and tested.

## Profile data boundary

The intended layout is conceptually:

```text
/data/OrbisU/
  shared/                 # settings, games, caches, themes, logs
  profiles/
    <profile-id>/
      mlc01/              # profile-specific Wii U saves and user data
      savestates/         # profile-specific save states
  migration/              # temporary/backup data during legacy migration
```

This is a design target, not an implemented filesystem layout. The final paths must be reconciled with Cemu's virtual MLC and all existing hard-coded PS4 paths before code is changed.
