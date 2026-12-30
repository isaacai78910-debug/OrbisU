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
- [x] Trace the MLC save path, save-state paths, and online staging boundary.
- [x] Implement profile storage, profile selection, and save-data routing in the PS4 integration patch.
- [x] Keep Wii U account/system save data shared; game saves and save states are profile-specific.
- [x] Add non-destructive first-profile migration of legacy saves and save states (source data is retained).
- [ ] Validate symlink behavior and profile switching on the PS4 filesystem; test interrupted migration and online staging.
- [ ] Instrument memory allocation/failure data before changing heap sizing or shader concurrency.
- [ ] Build on the PS4 toolchain and test on hardware.
- [x] Change the package identity and output filename to OrbisU (stable and lab package variants).\n- [ ] Finish renaming updater/release references and app assets while preserving credits and license notices.\n- [ ] Implement data-root migration from `/data/Crema` safely; the current runtime data root is intentionally unchanged.

## Current status

**Profile routing has been implemented in the PS4 integration patch, but is not yet built or hardware-tested.** The launcher Settings page now has a Save Profile selector and a Create New Profile option. The selected profile is applied when the app restarts into the next game. Cemu is configured to use that profile's virtual MLC; profile-local `usr/save` is used for game save data, while `usr/save/system` is linked to the shared MLC so Wii U account and online system data remain shared. Save states are stored under each profile. The first profile receives a non-destructive copy of the old save folder (excluding shared system data) and old save states; the legacy originals are retained.

The runtime data root remains `/data/Crema` for compatibility. The package identity is OrbisU, but not every runtime string/updater reference has been renamed. Build, patch-application, symlink support, and PS4 hardware tests remain outstanding; do not treat this as a verified release yet.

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

The implemented layout currently lives under the legacy `/data/Crema` root to preserve existing installations. `profiles/<profile-id>/mlc01` contains the profile MLC view; shared MLC folders are linked into it, while `usr/save` is profile-local except for the shared `usr/save/system` account directory. Save states are under `profiles/<profile-id>/savestates/`. Settings, controller profiles, games, caches, and global online configuration remain shared.
