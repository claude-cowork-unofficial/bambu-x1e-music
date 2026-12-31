# Bambu Lab X1E music

2,416 classical and traditional melodies as ready-to-run G-code for the Bambu Lab X1E. No filament is used. The nozzle and bed are switched off at the start and again before every song.

## How it works

The toolhead shakes a fraction of a millimeter, hundreds of times a second, so the motion itself makes the notes. The printer homes first, then stays at the middle of the bed.

## What is inside

- `Songs`: every song as its own file, in folders of 100
- `All Together/All_2416_Songs.gcode.3mf`: everything back to back, 39 hours 31 minutes
- `All Together/4-Hour Parts`: the same songs in 10 parts of up to 4 hours
- `SONGS.md`: the full list, with where each song starts and which part it is in

## More songs

The `More Songs` folder has 3,269 extra songs, 148 hours 15 minutes in all. Each set has its songs as single files plus an `All Together` folder.

- `Vivaldi_Four_Seasons`: Vivaldi, The Four Seasons (complete), 12 songs, 32 minutes
- `Classical_Library`: Classical Library (full pieces), 3,023 songs, 140 hours 1 minute
- `Freedoom_Game`: Freedoom (game soundtrack), 107 songs, 3 hours 54 minutes
- `OpenTTD_Game`: OpenTTD OpenMSX (game soundtrack), 30 songs, 55 minutes
- `Tanner_Helland`: Tanner Helland (film and game music), 44 songs, 1 hour 23 minutes
- `RPG_Chiptunes`: 15 Melodic RPG Chiptunes, 15 songs, 23 minutes
- `Roppy_Chop`: Original MIDI Album, 7 songs, 13 minutes
- `Game-Game`: Game-Game (game soundtrack), 17 songs, 33 minutes
- `Blitzdoughnuts`: Indiscriminate MIDI Music, 14 songs, 20 minutes

The list is in `More Songs/SONGS.md`. Who made each song, and its license, is in `More Songs/LICENSES.md`.

## How to play one

1. Copy a `.gcode.3mf` file to the printer's SD card or USB drive.
2. Start it from the printer's screen.
3. Press Stop whenever you want.

- Clear the bed first.
- Turn off bed leveling, flow calibration, vibration calibration, timelapse and AMS when you start it.
- Keep the speed on Standard. Other speeds change the pitch.
- The 39-hour file unpacks to about 1.1 GB, so leave room for it on the SD card. The 4-hour parts are about 110 MB each.

These files are only for the X1E. Each printer model has its own set.
