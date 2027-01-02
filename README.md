# Hokuto no Ken (PlayStation) — English Translation

English translation patch for **Hokuto no Ken** on PlayStation (Banpresto, 1996, SLPS-00369),
the Fist of the North Star fighting game released only in Japan.

Story mode tells an original tale in six chapters, with animated scenes that are **voice only**:
the game has not a single line of text to read. This patch adds **English subtitles** to every
spoken line, translated directly from the original Japanese dialogue, and translates all the
Japanese graphics in the game.

**Version 1.1 — December 28, 2026.** Download the patch from the [Releases](../../releases) page
or from the [`patch`](patch) folder.

| | | |
|---|---|---|
| ![Title](images/01-title.png) | ![Menu](images/02-menu.png) | ![Chapter](images/03-chapter.png) |
| ![Story](images/04-story.png) | ![VS](images/05-vs.png) | ![Fight](images/06-fight.png) |
| ![Story](images/07-story.png) | ![Password](images/08-password.png) | ![Credits](images/09-credits.png) |

## What you need

The Japanese disc in bin/cue format, single track:

```
Hokuto no Ken (Japan).cue
Hokuto no Ken (Japan).bin
```

| | |
|---|---|
| Size | 390,098,016 bytes |
| CRC32 | `3EF31153` |
| MD5 | `3ED615D8FB159E3034A3D45EAD85B6F3` |
| SHA-1 | `A2D925EA4A8C002131237ABDFDFCA19188A546B2` |

The disc is not included and never will be.

## How to apply

1. Apply the `.xdelta` file to the `.bin` with an xdelta patcher
   ([Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Delta Patcher, or from the command
   line `xdelta3 -d -s "Hokuto no Ken (Japan).bin" patch.xdelta "Hokuto no Ken (Japan) (English).bin"`).
2. The result is the English disc:

| | |
|---|---|
| Size | 391,302,240 bytes |
| CRC32 | `0370BE60` |
| MD5 | `94E31C7F4610B023479F999F1A12B304` |
| SHA-1 | `4D89E5A8CE5893BC6AEDF199F2A4276456B52F90` |

3. Use the English `.cue` file included in the release zip, or write one like this:

```
FILE "Hokuto no Ken (Japan) (English).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

The English disc is slightly longer than the original: this is normal.

Tested on a real PlayStation and with the Mednafen emulator: all six chapters and the ending
checked on screen. Reports are welcome in the [Issues](../../issues).

## What is translated

- **Subtitles** for every voiced scene of the six chapters and the ending: the original Japanese
  voices stay, and the subtitles appear under the pictures along with each line.
- The chapter title cards ("Chapter 2 — Nanto Revived" and the others).
- Title menu (Story, Versus, Options) and the game level option.
- The password screen with the names of the pressure points and "Strike the pressure points!".
- The fights: fighter names, the gauges (Skill, Charge, Aura), the VS screen.
- The technique menu during fights and the fighter select screen.
- The fighters' lines: on selection, during attacks and on victory (subtitled).
- The end-of-chapter and castle cards, the new challenger notice.
- The ending credits, redrawn in English, and "The End" in place of the final kanji.

Graphics that were already in English in the original game (New Game, Pass Word, Press Start
Button, the options, Winner, Continue? Yes No, Life, Pause) are left as they were.

Passwords work as in the original game.

## New in 1.1

- Translated the in-fight technique menu, which was still in Japanese.
- Subtitles in the animated fight scenes and for the fighters' lines.
- Added missing story lines, including the opening narration.
- Translated the fighter select screen, the end-of-chapter and castle cards and the new challenger notice.
- Dialogue reviewed and corrected.

Apply the patch to the original Japanese disc, not to one already patched with 1.0. Passwords still
work; emulator save states made with 1.0 should not be used.

## The text

The [`text`](text) folder contains the English script:

- `chapter-1.txt` … `chapter-6.txt` — all the subtitles, in the order they appear.
- `battle-lines.txt` — the lines spoken in battle.
- `fighters.txt` — the fighter names.
- `credits.txt` — the ending credits.

## Technical notes

- The story scenes are still pictures with voices: a small program added to the game recognizes
  which line is starting and draws the right subtitle under the picture.
- The drawn graphics are rebuilt inside the same files, in the same style as the original.
- The ending credits are redrawn with the game's own system (scrolling 8×8 tiles).

## Credits

(C)2026 English Translation: Segata Kenshiro

Free fan work, not affiliated with Banpresto, Bandai Namco, Toei Animation or the rights holders
of Hokuto no Ken.

## Support me

My work is free and always will be, but if you feel like it, you can buy me a coffee on [Ko-fi](https://ko-fi.com/segatakenshiro)!
