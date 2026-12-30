# Command reference

[![English](assets/english.svg)](reference.md) [![Русский](assets/russian.svg)](reference.ru.md)

[← Installation and quick start](../README.md)

## Commands

| Command | Purpose |
|---|---|
| `MOTOR_MUSIC_PLAY FILENAME=a1-start.gcode` | Validate and play a sound-only file from `tune_directory`. |
| `VOICES=X` / `XY` / `XYZ` | Optional argument to `MOTOR_MUSIC_PLAY`; select a nonempty subset of configured parts. |
| `PRE_HOME=1` | Optional argument to `MOTOR_MUSIC_PLAY`; allow short, one-microstep playback before homing and enable selected motors. |
| `DRY_RUN=1` | Optional argument to `MOTOR_MUSIC_PLAY` or `MOTOR_MUSIC_TEST`; validate without enabling motors or moving. |
| `MOTOR_MUSIC_TEST VOICE=Y NOTE=46 DURATION=200` | Play A4 / 440 Hz for 200 ms on one configured voice. |
| `M1006 S1` … `M1006 W` | Buffer and play directly; normal homing/enable checks apply. |
| `MOTOR_MUSIC_CLEAR` | Discard a buffered `M1006` sequence. |

`FILENAME` must be in `tune_directory`. Voice letters are case-insensitive;
duplicates, unknown letters, and unconfigured voices are rejected. Selection
never remaps a part or changes the saved profile.

`MOTOR_MUSIC_TEST`: `VOICE` defaults to Y; `NOTE` defaults to 46, accepts 1–72;
`DURATION` defaults to 200, accepts 10–1000 **milliseconds**. `PRE_HOME` is an
argument of file playback, not of test notes or raw `M1006`.

## Configuration

| Setting | Type | Default | Meaning |
|---| --- |---:|---|
| `voice_x` | String | Explicit mapping | Chord part of the line. Each motor may be used once. |
| `voice_y` | String | Explicit mapping | Base part of the line. Each motor may be used once. |
| `voice_z` | String | Explicit mapping | Main theme part of the line. Each motor may be used once. |
| `amplitude_steps` | Integer | 1 | Maximum excursion in configured microsteps; 1–32 on 16 microsteps. |
| `max_frequency` | Integer | *none* | Maximum selected-note frequency in Hz; configurable range 30–6000. |
| `max_excursion` | Float | 0.1 | Maximum excursion from the starting position in mm; up to 0.5. |
| `max_step_rate` | Integer | *none* | Maximum combined step rate. This is mainly made for the low-performance hardware and limit just so that the system will not be overloaded. |
| `max_duration` | Integer | 15 | Maximum file/sequence length in seconds; up to 30. This is intended for preventing the system overload. |
| `position_margin` | Float | *none* | Required clearance from axis limits in mm, can be at least 0.1. |
| `allow_during_print` | Boolean | False | Allows playback while printing or paused, and allows insertion of M1006 in slicer start G-code. |
|  `allow_unhomed_axes` |  Boolean | False |  Allows engaging the motors temporarily and play the melody, without prior homing. |
| ~~`high_pitch_hack`~~ | Boolean | True | **To be implemented.** Use A5 as the reference tone (seen in all Bambu printers) instead of A4. A5 has a pitch double the A4, thus it is called that. |
| `tune_directory` | String | {Printer config directory} `/tunes` | Directory containing sound-only files. |

The [full profile](../examples/motor_music_3voice.cfg) maps three parts to
corresponding motors and sets `max_step_rate: 3000`. Stock A1 start and finish
tunes peak at about 2359 and 2490 combined steps/s with one-microstep amplitude.
The [single-motor profile](../examples/motor_music.cfg) maps only Y to motor X
and uses the default 2000-step limit.

One configured microstep is `rotation_distance / steps_per_rotation`, with
microsteps and gearing included. For typical 200-step, 16-microstep, 40 mm/rev
XY axes it is 0.0125 mm. For an 8 mm/rev Z axis it is 0.0025 mm.

## Operating limits

- Normal playback requires homed XYZ, enabled selected motors, and an interior park.
- `PRE_HOME=1` permits unknown coordinates but never invents them. It enables
  selected motors and leaves them on. Limits: 3 seconds, amplitude 1, and a
  configured microstep no larger than 0.025 mm. Known axes retain limit checks.
- `allow_during_print` is still required for playback from a print job,
  including `PRE_HOME=1`.
- ~~Cartesian only.~~ This limit has been broken by [@Bunny350](https://github.com/Bunny350) as it just worked on his CoreXY hardware, after removing the restrictions. Be noted that it can only drive one of each axis if there is another driver on one axis. However, two (or more) physical motors on one driver may be treated as one `stepper`.
- Independently driven multi-motor axes are currently unsupported.
- Reversals create substantial MCU traffic. Step-rate limits do not guarantee
  UART/USB/CAN capacity. Increasing amplitude increases motion and traffic.
- A failure after low-level queuing starts shuts Klipper down rather than letting
  printing resume after a potentially incomplete oscillation. Normal cancel does
  not immediately discard queued steps; `M112` is the emergency stop.

## Bambu Lab M1006 format

| Axis (A-series) | Part[^wiki-ref] | Note | Duration | Volume |
|---| --- |---|---|---|
| X |  Chord| `A` | `B` | `L` |
| Y |  Base| `C` | `D` | `M` |
| Z | Main theme | `E` | `F` | `N` |

Notes 1–72 map to MIDI `note + 23`, for example, 37 being C4 and 46 being A4. Zero is silence.
The reference tone Bambu printer makes is 880Hz/A5, while the typical reference tone is 440Hz/A4.
Durations are integer centiseconds, for example, `D20` means 20 centiseconds and 200 milliseconds on the base part of the melody. Each line starts its parts together and lasts as long as its longest part. Missing parts are silent in that slice. Volumes 0–100 persist; notes and durations do not.

```gcode
M1006 S1
M1006 C46 D20 M100
M1006 C0 D10
M1006 C49 D20 M100
M1006 W
```

Only `M1006` lines belong in a directly pasted sequence. File playback also
accepts known bare `M17`, `M18` axis wrappers, `M400` / `M400 S1`, and
`M73 P… R…` Gcode without executing them. Motion, heating, motor-current
commands, multiple sequences, malformed fields, and incomplete files are rejected.
Files are limited to 128 KiB, 1024 buffered data/setup lines, and 200 centiseconds
per part per slice, plus the configured total-duration limit.

## Troubleshooting

| Symptom | Solution |
|---|---|
| Only three notes with `VOICES=X` | This is the chord part (or A-series X axis). Use Y for the lead or XYZ for the arrangement. |
| “Voice <part> is not configured” | Use the full profile for all seven combinations. The single-motor profile exposes only Y. |
| “Home XYZ and park clear of the endstops” | Home and park, or explicitly use `PRE_HOME=1` for short pre-homing file playback. |
| “Park <axis> away from its limits” | Play before the boundary park; preserve `position_margin` and excursion clearance. |
| “Music during in a printing state is disabled” | If you really want to use this feature when the printer is in the printing state, set `allow_during_print to True.` |
| “Combined step rate <step rate> exceeds max_step_rate” | Stock three-voice tunes need the full profile's 3000-step limit. More amplitude may need more bandwidth. |
| Updated code seems unchanged | Restart the Klipper service, not just G-code `RESTART` or `FIRMWARE_RESTART`. |
| Uneven loudness or rattling | Equal excursion does not mean equal acoustic output. Compare voices individually; no printer-specific equalization is implemented. |

At amplitude 1, all nonzero volumes round to one microstep. Volume is coarse,
not calibrated loudness control. Frequency-dependent motor/frame resonance and
different mechanics affect sound; Bambu's acoustic tables are not reused for
other printers.

[^wiki-ref]: Found in the ~~modified version of signal~~ and the ~~wiki article~~ (which was removed probably just after this update). We're glad that we have enough materials before their discontinuations.
