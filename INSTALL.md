# Installing the End Sector English translation (v1.0.1)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of End Sector (Japan).

## What you need

- **End Sector (Japan)** (product code SLPS-01584): one `.cue` and one `.bin` file (a single data
  track).
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `End Sector (Japan).bin` | 684,932,976 bytes | `991569642160290e4b1c4d67e851e1b33a3dd88c` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator, such as DuckStation.

## What is in the zip

| File | What it is |
|---|---|
| `EndSector-EN-v1.0.1.xdelta` | The patch |
| `End Sector (English).cue` | The cue sheet for the patched image |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `End Sector (Japan).bin`
2. XDelta patch = `EndSector-EN-v1.0.1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `End Sector (English).bin` and put `End Sector (English).cue` from
   the zip next to it.

### With the command line

```
xdelta3 -d -s "End Sector (Japan).bin" EndSector-EN-v1.0.1.xdelta "End Sector (English).bin"
```

Then put `End Sector (English).cue` from the zip next to the result.

Open `End Sector (English).cue` in your emulator.

### Check the result

The patched file is 689,244,192 bytes (a little larger than the original), with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| `End Sector (English).bin` | `e6405510d428b9be3c507f1ef1323e7ea2c201db` |

## After patching

Start a new game. A save made with the Japanese game stores the hero's name in kana, which the
English version cannot show. An emulator save state made on the Japanese game keeps the old program
and text in memory, so boot the game fresh instead. In-game saves on a memory card work.

For two-player battles and card trades in the Battle Arena, plug in a second controller and give
each player their own memory card.
