# video2bruce

A Python script that turns a video or GIF into a self-contained JS video player
for the M5Stack Cardputer running Bruce.

## How it works

1. Frames are extracted with **ffmpeg** (for video) or **Pillow** (for GIF) and
   scaled down to fit the small screen.
2. A shared palette is built (8 colors by default) and the frames are quantized.
3. Each frame is encoded into an **RLE** string of printable ASCII characters.
4. The frames are written into `.bin` chunks (~12 KB), and a `.js` player is
   generated alongside them that reads the chunks from the SD card and draws
   them with `display.drawFillRect`.

Chunking is needed because `storage.read` on the Cardputer is capped at ~16 KB
per read.

## Requirements

```
pip install pillow
```

Plus **ffmpeg** in `PATH` — needed for any input other than `.gif`.

## Usage

```
python video2bruce.py input.mp4 -o player.js
```

The result is a `player/` folder containing:

```
player/
  player.js
  player_000.bin
  player_001.bin
  ...
```

Copy the **contents** of the `player/` folder to the **root of the SD card**,
insert the card into the Cardputer, and launch `player.js` from the Bruce menu.
Exit with the `` ` `` key.

## Example

Convert a GIF at 96×54, 10 fps, 16 colors, capped at 120 frames:

```
python video2bruce.py cat.gif -o cat.js -W 96 -H 54 --fps 10 --colors 16 --max-frames 120
```

This produces a `cat/` folder with `cat.js` and `cat_000.bin`, `cat_001.bin`,
… Copy everything from `cat/` to the SD card root and run `cat.js`.

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-o, --output` | `player.js` | output `.js` name (and folder) |
| `-W, --width` | `80` | frame width in "pixels" |
| `-H, --height` | `45` | frame height |
| `--fps` | `8` | frames per second |
| `--colors` | `8` | palette size |
| `--max-frames` | `240` | maximum number of frames |
| `--chunk-kb` | `12` | size of each `.bin` chunk (KB) |

## Tips

- Keep `--width`/`--height` small: the image is stretched to the 240×135 screen
  by an integer scale factor.
- More colors and more frames mean a bigger size and slower reads from the SD
  card.
