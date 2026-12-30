# OrbisU development tracker

This file tracks work on the `optimize/ps4-memory-stability` branch. It distinguishes implemented code from work that still needs a PS4 build and hardware validation.

## Scope agreed

- Profiles isolate **Wii U game save data and save states only**.
- The Wii U system account directory (`mlc01/usr/save/system`) remains shared so online accounts and online staging are not split between profiles.
- Graphics, controls, emulator settings, installed games/updates, library paths, shader/pipeline caches, themes and other shared app data remain global.
- Existing Crema data must remain recoverable during migration.
- Original Crema/Cemu contributors and license notices must be retained.

## Verified repository findings

- Cemu game saves live below `mlc01/usr/save`; account data is below `mlc01/usr/save/system`.
- Crema save states were previously stored below `/data/Crema/savestates/<title-id>/`.
- The PS4 patch sets the app data root to `/data/Crema`.
- The PS4 patch contains the emulator integration; the complete Cemu source tree is supplied externally by the build scripts.
- The PS4 memory allocator has a main dlmalloc heap, optional direct-memory overflow heap, and per-thread arenas. Increasing heap sizes blindly could reduce memory available to Piglet/Mesa and Sony shader compilation.

## Milestones

- [x] Confirm the OrbisU fork and create an isolated development branch.
- [x] Inspect the current save-data paths and PS4 heap allocation strategy.
- [x] Record the agreed profile scope: game saves and save states are isolated; account data/settings remain shared.
- [x] Trace the Cemu MLC path, save-state paths, and online staging path.
- [x] Implement profile creation, listing, selection, and active-profile persistence in the PS4 launcher.
- [x] Route Cemu's MLC to the active profile while keeping user-data/config/cache roots shared.
- [x] Share the MLC system-account directory between profiles; keep game save folders profile-local.
- [x] Copy legacy Crema game saves (excluding shared system accounts) and save states into the first profile without deleting the originals.
- [ ] Add automated validation for profile switching, missing profiles, interrupted migration, and legacy saves.
- [ ] Build on the PS4 toolchain and test on hardware, including online account staging and save/load behavior.
- [ ] Instrument memory allocation/failure data before changing heap sizing or shader concurrency.
- [x] Change the package identity and output filename to OrbisU (stable and lab package variants).
- [ ] Finish renaming updater/release references and app assets while preserving credits and license notices.
- [ ] Implement data-root migration from `/data/Crema`; the runtime data root remains unchanged intentionally.

## Profile storage

The implemented layout currently remains under the legacy root to avoid an unrelated data-root migration:

```text
/data/Crema/
  profiles/
    active.txt
    p0001/
      name.txt
      mlc01/
        usr/save/                 # profile-specific game saves
      savestates/                 # profile-specific save states
    p0002/
      ...
  mlc01/
    usr/save/system/              # shared Wii U account data
  settings.xml                    # shared
  controllerProfiles/             # shared
  cache/                          # shared
  games/                          # shared
```

At startup, the launcher/runtime initializes the first profile, copies legacy game saves and save states into it once, and leaves the old data in place. Each profile MLC links shared MLC content and the shared `usr/save/system` account directory; only the remaining `usr/save` title folders are profile-local. The active profile is applied before the game starts. Selecting a profile in the launcher updates the active profile; launching a game restarts the app, so Cemu starts with the selected MLC.

## Current status

**Profile routing is implemented in the PS4 integration patch, but it is not yet build-verified or hardware-tested.** The launcher exposes a Save Profile selector and Create New Profile action. Cemu's MLC path is redirected in memory to the active profile, while the user-data, config and cache roots remain shared. Save states use the active profile path. Online account files remain shared through the linked `usr/save/system` directory.

No claim is made that a PKG has been built or that profile switching/online staging has passed on a PS4. Those are the next validation steps.
