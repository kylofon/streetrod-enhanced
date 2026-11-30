# Changelog

## 0.3.0

- Key bindings: the race keys (gas, brake, steering, shift, A / Z gear up / down, sound on / off) can be changed
  (`--keys`); without it the keys are the original's.
- Launcher: Game settings > Key bindings, with a key button per action, in place of the keys reminder.
- Launcher: the window shows only the game files; Start, Graphics, Sounds and Key bindings are pages
  of the Game settings menu, each with Apply and Cancel.
- Frame rate: `--fps N|auto` caps it and `--vsync on|off` switches VSync; Game settings > Graphics has a Frame rate
  choice. Thanks to bsvdoom.
- Enhanced view: drawn on several processor threads, and the left side mirror at the output resolution. Thanks to
  bsvdoom.

## 0.2.0

- Separate music and sound effects volumes (`--music-volume`, `--sfx-volume`).
- Launcher: menus (File > Preferences with Always on top, Game settings > Sounds, About), as in Aces of the Pacific Enhanced.
- Launcher: Game settings > Sounds, with sliders for the music and sound effects volumes.

## 0.1.0

- Project started from the faithful Street Rod port, with its launcher renamed "Street Rod Enhanced".
- Enhanced road view in races and drives through town, redrawn smoothly at the display's rate (`--motion-delay`).
- High resolution (`--res-scale`) with anti-aliasing (`--aa`).
- Redrawn: the road, kerbs, sidewalks, sky, horizon, roadside objects, signs, banners, town walls, the opponent,
  the police car and the rear-view mirror.
- `--classic` shows the original picture only; `--town off` leaves the drives through town original.
- Launcher: a Picture box; the Program field refuses a DOS program such as `SR.EXE`.
