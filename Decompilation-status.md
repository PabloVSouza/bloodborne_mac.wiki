# Decompilation status

*Last updated: 2026-10-10.* What the [decompilation](Decompilation) has done so far, and what is next.

## Milestones

| | Goal | Status |
|---|---|---|
| M0 | Function table, library labels, CPU profile, Ghidra, record and replay | ✅ Done |
| M1 | Pilot: about 50 hot functions decompiled, checked and running in the game | 🟡 In progress: 3 of ~50 |
| M2 | A whole subsystem | ⬜ |
| M3 | The main loop's hot paths | ⬜ |
| M4 | The engine's graphics on Metal | ⬜ |

## Native functions

| Function | Offset | Library | Checked against | In the game |
|---|---|---|---|---|
| A bit field of an object | `0x1089910` | not labelled | 50 of 50 recorded calls | ✅ |
| Box against frustum (0 outside, 1 crossing, 2 inside) | `0x22928a0` | Dantelion2 | 50 of 50 recorded calls | ✅ |
| `CSPlainAdaptiveMutexImp`: release | `0x2036a40` | Game (`Sys/Util/SyncObject`) | 50 of 50 recorded calls | ✅ |

In the game, the native functions run about 250,000 times a second in the Hunter's Dream. Each call
still goes through the translator's dispatcher, which costs about 2 FPS there; calling them
straight from translated code is next.

## Recorded and replayed (originals)

Calls of these functions replay exactly from their recordings, so they are ready to be written:

| Offset | Library | What it is | Recorded calls that replay |
|---|---|---|---|
| `0x2085730` | Dantelion2 | `DLRegularHeap`: allocation | 50 of 50 |
| `0x20858a0` | Dantelion2 | `DLRegularHeap`: release | 50 of 50 |
| `0x227e230` | Dantelion2 | A scene list walk (virtual calls) | 50 of 50 |
| `0x103c4b0` | FD4 | Not identified yet | 50 of 50 |
| `0x21b8710` | Not labelled | The job system's worker loop | 31 of 50 (the others: other threads' writes; not a target) |

## The game's code

| Library | Functions | Code |
|---|---:|---:|
| Game (`SPRJ`) | ~31,000 | 6.5 MiB |
| Havok 2014.1 | ~24,700 | 9.2 MiB |
| Dantelion2 (FromSoftware core library) | ~17,400 | 4.7 MiB |
| Scaleform GFx (menus, HUD) | ~12,300 | 3.2 MiB |
| FD4 (FromSoftware engine) | ~9,600 | 2.9 MiB |
| FMOD Ex 4.44.50 | ~6,400 | 1.3 MiB |
| Lua, YEBIS, zlib | ~4,400 | 1.7 MiB |
| Not labelled yet | ~56,300 | 10.4 MiB |
| **Total** | **162,959** | **~40 MiB** |

Labels are a first pass; the boundaries between the game, FD4 and Dantelion2 are approximate.

The main thread is about 95% busy in the Hunter's Dream; 287 of its functions ran in a 5-second
profile, and the busiest 69 took half of its time. The busiest one (13.8%) is the job system
waiting for worker threads.

## Next

1. Call native functions straight from translated code (no dispatcher on each call).
2. Record more functions, in more places (the clinic, combat, menus), so the checks cover more
   paths.
3. Write the next functions: the allocator (`DLRegularHeap`), then the hottest game and engine
   functions of the profile.

## Updating this page

Update the date, the milestone table, and a row per function when it is checked or goes into the
game. Numbers come from `tools/decomp/replay.sh` (checks) and the game's log (`Native: ... calls/s`).
