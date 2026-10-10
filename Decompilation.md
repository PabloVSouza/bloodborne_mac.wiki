# Decompilation

The long-term goal of the project: replace the game's own code with native arm64 code, one function
at a time, while the game keeps running. The end state is a native port, with the engine's
graphics drawing with Metal directly instead of going through PS4 command buffers, shadPS4 and
MoltenVK.

**Progress:** [Decompilation status](Decompilation-status) · **Technical plan:**
[docs/DECOMPILATION.md](https://github.com/PabloVSouza/bloodborne_mac/blob/main/docs/DECOMPILATION.md) ·
**Code:** the [`decomp`](https://github.com/PabloVSouza/bloodborne_mac/tree/decomp) branch

## How it works

1. **Find the functions.** The executable keeps its unwind tables, so every one of its 162,959
   functions is known, with exact boundaries. Source paths in its messages tell which library each
   belongs to: the game itself, FromSoftware's engine (FD4, Dantelion2), or licensed middleware
   (Havok, FMOD, Scaleform, YEBIS, Lua).
2. **Choose by profile.** A CPU profile of the running game shows where the time goes; the hottest
   functions of FromSoftware's code come first.
3. **Record.** While the game runs, calls of a chosen function are recorded: the memory it reads,
   the memory it writes, and the calls it makes.
4. **Decompile.** Ghidra gives rough C and the exact instructions; the native version is written
   from them, matching floating point operation by operation.
5. **Check.** The native version is replayed against the recordings and must produce the same
   results, writes and calls.
6. **Replace.** The game calls the native version instead of the original, behind a switch, so a
   wrong one can be found by turning them off.

## Rules

- **Only FromSoftware's code.** Havok, FMOD, Scaleform, YEBIS, Lua and zlib are licensed libraries:
  they keep running translated.
- **Always playable.** Every step keeps the game running; nothing waits for a full rewrite.
- **Checked, not trusted.** A function goes in only after it matches its recordings.
- **Not published.** Decompiled code is derived from the game's code. It is kept in a private
  repository and never published here. The tools are this project's own code and are public.
