# OrbisU development tracker

This file tracks work on `optimize/ps4-memory-stability`. Implementation status is kept separate from build and hardware validation.

## Agreed scope

- Each profile has separate Wii U game saves and save states.
- Wii U system/account data, graphics, controls, emulator settings, game library, themes and shader/pipeline caches remain shared.
- Existing Crema saves and save states must remain recoverable.
- Original Crema/Cemu contributors and license notices must be retained.

## Profile implementation now present in the PS4 patch

- [x] Add a profile manager with a default Player 1 profile, additional numbered profiles, selection and creation from the launcher.
- [x] Route Cemu's MLC to the active profile while keeping Cemu's user-data path, config path and cache path shared at `/data/Crema`.
- [x] Keep `mlc01/usr/save` profile-specific, except `usr/save/system`, which is linked to the shared MLC system-save directory. This keeps account data and online staging shared.
- [x] Keep Crema save states under the active profile.
- [x] Copy legacy `/data/Crema/mlc01/usr/save` game-save data (excluding `system`) and legacy `/data/Crema/savestates` into Player 1 on first initialization. The original legacy folders are not deleted.
- [x] Refuse startup if profile initialization, legacy-copy, or MLC-link preparation reports an error.
- [ ] Build the modified Cemu source with the PS4 toolchain.
- [ ] Verify symlink behavior, online account staging, save isolation and migration on a PS4.

## Storage layout implemented

```text
/data/Crema/
  games/                       # shared game library
  cache/                       # shared shader/pipeline caches
  settings.xml                 # shared Cemu settings
  profiles/
    active.txt                 # selected profile ID
    p0001/
      name.txt                 # Player 1
      mlc01/
        usr/save/              # Player 1 game saves
        usr/save/system -> /data/Crema/mlc01/usr/save/system
      savestates/              # Player 1 save states
    p0002/
      mlc01/usr/save/          # Player 2 game saves
      savestates/              # Player 2 save states
  mlc01/
    usr/save/system/           # shared Wii U account/system data
```

The other MLC directories are shared into each profile. The profile manager uses numbered IDs (`p0001`, `p0002`, ...); the launcher shows their display names. Selecting a profile takes effect on the next game start because the launcher and emulator run in separate processes.

## Other verified findings

- Cemu Wii U game saves are stored below `mlc01/usr/save`.
- The PS4 integration is maintained as `patches/cemu-ps4.patch`; the complete Cemu source tree is supplied externally to the build scripts.
- The runtime data root remains `/data/Crema` for compatibility. The package identity/output names were changed to OrbisU, but a full data-root rename/migration to `/data/OrbisU` has not been attempted.
- The PS4 allocator uses a main dlmalloc heap, optional direct-memory overflow heap, and per-thread arenas. Increasing heap sizes blindly could reduce memory available to Piglet/Mesa and Sony shader compilation.

## Remaining work

- [ ] Compile and fix any toolchain/compiler errors in the external Cemu build.
- [ ] Test profile switching with two games and confirm their saves do not cross over.
- [ ] Test Pretendo/private/offline staging to confirm account data remains shared and restored correctly.
- [ ] Test first-run migration with existing saves and save states; confirm original legacy data remains intact.
- [ ] Instrument allocation failures, free space, fragmentation and peaks before changing heap sizing or shader concurrency.
- [ ] Finish remaining user-visible Crema references in updater/release metadata and app assets while preserving credits and license notices.
- [ ] Only after successful build and testing, consider migrating the runtime data root from `/data/Crema` to `/data/OrbisU`.
