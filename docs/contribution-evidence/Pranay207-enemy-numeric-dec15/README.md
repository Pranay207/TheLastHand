# Enemy numeric validation reproduction

Source: upstream `2315ff45b8428456f96d23ab79b01d79523fddb3` on December 15, 2026. A fresh Windows/MSVC Release
build was made from this commit. The application source was unchanged.

## Result

The enemy loader accepts out-of-range fractional JSON values that should fail
the documented bounds. The integer controls fail as expected.

| Case | Changed field in `data/enemies/brute.json` | Exit | Actual result |
| --- | --- | ---: | --- |
| baseline | none | 0 | valid |
| negative-fractional-coins | `coins: -0.5` | 0 | valid |
| negative-integer-coins | `coins: -1` | 1 | `coins must be 0-1000` |
| over-limit-fractional-hp | `hp: 10000.5` | 0 | valid |
| over-limit-integer-hp | `hp: 10001` | 1 | `hp must be 1-10000` |

All five runs use isolated copies of the complete committed `data/` directory.
Each non-baseline case changes exactly one field in the same enemy file.
The original checkout and its content remain unchanged.

## Reproduce

1. Build the pinned source with the repository's documented CMake steps.
2. Copy the complete `data/` directory into a new, disposable working folder.
3. In the copied `data/enemies/brute.json`, set only `coins` to `-0.5`.
4. Run the built executable with `--validate` from that disposable folder. It
   prints the all-valid summary and exits 0.
5. Repeat with a fresh data copy for each table row. `fixtures/` includes the
   exact enemy JSON for each case; keep the other committed data files intact.

On Windows/MSVC the executable is `build/Release/the_last_hand.exe`; pass its
absolute path when running from the disposable fixture directory.

## Source analysis and proposed scope

[`src/data.cpp`](https://github.com/opencodeiiita/TheLastHand/blob/2315ff45b8428456f96d23ab79b01d79523fddb3/src/data.cpp) loads these values with `j.value` into
integer fields. Numeric conversion occurs before `ValidateOne` checks the
ranges, so validation no longer sees the original fractional value.
[`examples/enemy.json`](https://github.com/opencodeiiita/TheLastHand/blob/2315ff45b8428456f96d23ab79b01d79523fddb3/examples/enemy.json) documents coins 0–1000 and
HP 1–10000; [`src/data.hpp`](https://github.com/opencodeiiita/TheLastHand/blob/2315ff45b8428456f96d23ab79b01d79523fddb3/src/data.hpp) defines those limits.

The focused correction is to check the original JSON type/value before
conversion, retain existing defaults and valid integer behavior, and add
regression coverage for the two boundaries. Maintainer approval is requested
before changing application files or deciding the final test-file scope.

## Actual checks and provenance

- Fresh configure and Release build passed on Windows/MSVC.
- raylib 5.5 and nlohmann/json 3.11.3 were supplied from previously verified,
  pinned source archives. The configure log preserves the actual arguments.
- `ctest --test-dir build -C Release --output-on-failure`: **2/2 passed**.
- The unchanged data control passed; the two integer controls failed with the
  expected range messages; both out-of-range fractional cases were accepted.
- No GUI or gameplay behavior is claimed by these command-line checks.

`reproduction.json` records the source/native-input hashes, fresh binary hash,
case values and complete validation output. `logs/` contains the actual build,
CTest and five case logs. Local user-directory prefixes are redacted from the
build logs. `fixtures/` contains copied existing enemy content with the stated
single-field changes, credited to the linked source; it is diagnostic data,
not a new enemy submission.
