# Windows build evidence — Pranay207

For TheLastHand issue #2, tested from a fresh checkout of `16cef9daa0296b1c6574e0a8f5f61dbd007853ad`
after guild profile PR #82 was merged. The submission changes only
`guild-member/Pranay207.md`.

- Windows 11 Home Single Language 10.0.26300 (x64).
- Visual Studio 2022 Build Tools, MSVC 19.44.35228.0, CMake 3.31.6.
- The initial dependency-fetch command failed with a raylib Git RPC reset.
  The successful retry used verified archives of the unchanged pinned versions:
  raylib 5.5 (`c1ab645ca298a2801097931d1079b10ff7eb9df8`) and
  nlohmann/json v3.11.3 (`9cca280a4d0ccf0c08f47a99aa71d1b0e52f8d03`).
- Release compilation and `the_last_hand.exe --validate` passed.
- The documented CTest command exited 8: Visual Studio requires `-C Release`.
  With that flag, `data_valid` passed (1/1).
- `map.jpg` is the actual native game-window capture. The game was launched
  from the checkout root, rendered the map and HUD, and exited 0 with Escape.

The logs are real command output. Local home and checkout paths are replaced
with angle-bracket placeholders for privacy. No game or build source was
edited for this test. These evidence files live separately on the fork's
evidence branch and are not part of the one-file upstream PR.
