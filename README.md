# TrackAnalysis

Analysis of rodent position tracking data (`.dat` files from Tracker and iTrack) for place avoidance, place preference, open field and water maze experiments.

**Current version: 2.53 (28.12.2026)**. The number is `TRACKANALYSIS_VERSION` in `Track.h`.

## Build

```
make PROG=./TrackAnalysis
```

This makes the program in the current directory. On a Mac, `make` is in the command line developer tools (`xcode-select --install`). Compiler warnings are expected. Use `make clean` to remove the compiled files.

Plain `make` installs to `/usr/local/bin/TrackAnalysis` and replaces the installed version.

## Run

Work in a directory that contains `DATfiles`, `TBLfiles`, `SUMfiles` and `PSfiles`. The options also need `TMSfiles` (TimeSeries), `ZAfiles` (ZoneAnalysis), `TAfiles` (TargetAnalysis) and `MAPfiles` (DwellMap). Type `?` at a prompt for the instructions.

## Changes in version 2.53

### Changes that can alter results

Compare results from 2.52 and 2.53 with care if you use any of these.

| What | Before | Now | Affects |
|---|---|---|---|
| Interpolation of missed samples | Each step was rounded, so slow movement was lost and the animal stayed still and then jumped | Position is interpolated from the start of the gap and rounded once | Path, speed and time measures in recordings with many missed samples |
| Distance to the shock zone | Wrong for half of the zone if the inner radius is above 0. The sides of the zone were measured to the point at the same radius as the animal | Distance to the nearest point of the zone | TimeSeries (`.tms`) |
| `IgnoreOnlineState` | Counted the shocks that were recorded. TimeSeries and ZoneAnalysis were not done | Simulates entrances and shocks from the zone and shock parameters in the header and ignores the recorded states. TimeSeries and ZoneAnalysis are done | All runs with `IgnoreOnlineState` |
| Joined (concatenated) files | The clock went back at the first sample of each added file. The columns of the last file were used to read every file | Time is continuous and each file is read with its own columns | Joined files |

The limits for interpolation have not changed: gaps of less than 3 s and less than 15 cm (`Track.h`).

### Fixes

- **Batch size:** files were left open, so large batches stopped producing results when the limit on open files was reached (often 256 on a Mac). There is no longer a limit from open files.
- **Files organized as trials:** the first trial was analysed again and again without end. Each trial is now analysed once.
- **Long file names:** names of 50 or more characters crashed the program. Names can now be up to 255 characters including the extension.
- **Missing output directories:** the program reports them and does not crash.
- **DwellMap with TimeSeries:** the time series was written into the `.map` file.
- **Values that are not numbers:** a value such as the `*` in the Flags column was skipped using the width of the value before it, which could crash or misread the rest of the line.
- **Tracker version:** the version was not read from headers such as `iTrack test version 1.03`, which have an extra word. The program then used whatever value was in memory, so the number of entrances could be wrong, often 0, depending on the computer and compiler. Recordings with this header that were analysed with 2.52 or earlier should be checked.
- **Place preference:** drawing the events crashed the program for some files. The target is now also used for the colour of the events.
- **Animal never detected:** the longest time avoided was a random number. It is now the duration.
- **Memory:** memory is freed after each file.
- **Instructions:** the program returns to the prompt after `?`.
- **Compilers:** builds with current versions of clang and GCC. The old compiled `.o` files are no longer in the repository.

### Additions

- **Older formats:** FGX, DTtracker and early preference files can be analysed. See Older formats.
- **Skipped files have an entry.** If a file is missing or can't be read, its name appears with `-NoFile(s)` and empty columns in the `.tbl`, and with a note in the `.sum`.
- **Instructions for joining files.**

## Joining files: which parameters are used

The **last file on the line** sets the parameters for all of the files on that line: paradigm, shock zone, shock parameters, pixels per cm, and arena center and diameter. If the last file has no shock zone, none of the joined data are analysed with one. Only join files that have the same parameters.

If any file on the line can't be read, the whole line is skipped.

## Simulating a shock zone

To analyse a zone that was not defined during the recording, add `%ReinforcedSector.0 ( CENTER_ANG WIDTH INNER_RADIUS OUTER_RADIUS )` and `%ShockParameters.0 ( LATENCY DURATION MIN_INTERSHOCK_INTERVAL REFRACTORY )` to the header of a copy of the `.dat` file, and run with `IgnoreOnlineState`. The output does not say that the results are simulated, so keep track of this yourself.

## Known limitations

- DwellMap keeps only the last trial of a file organized as trials.
- TimeSeries also writes distances for files without a shock zone. They are not meaningful.

## Testing of version 2.53

Six recordings (iTrack 1.22 and 2.10, Tracker 2.33 and 2.36) were run in 8 modes after each change. The shock zone distances match an independent calculation. Simulating the real zone gave the recorded entrances and shocks exactly in one recording and to within one shock in another. In a recording with many missed samples they match only if the track is not filtered (`DoNotFilterTrack`).

The 144 recordings in `FentonLab/TrackAnalysisTest` were then run in 5 modes without crashes. For the water maze (`Watermaze 60`), time in the target matches an independent calculation and the time to the first entrance is within 0.12 s.

All 144 are analysed. Version 2.52 did not analyse 24 of them (see Older formats).

## Older formats

These did not run in version 2.52 because of missing columns or header lines.

- **FGX and DTtracker avoidance:** they do not have `Sectors`, so it is found from the position and the zone in the header. Recorded `Sectors` are never changed, even if they are all 0.
- **DTtracker:** `RedX` and `RedY` are read as positions. If a file has Room and Arena positions, each frame is analysed with its own positions and has its own row in the `.tbl`.
- **FGX preference:** `FeederState` is used as the state because it has the same codes. A missing `%FeederMode` means Position.
- **Preference files without a feeder column** no longer need the `Watermaze` option.

FGX avoidance files from May 2001 or later have their entrances and shocks calculated from the position, as in version 2.52, so the counts can differ from the shocks that were recorded.
