[README.md](https://github.com/user-attachments/files/35928960/README.md)
# lyrics-displayer# LCD Lyrics

Show song lyrics on an Arduino character LCD, in time with the music.

`index.html` is a browser tool that turns timed lyrics (an LRC file) into a ready-to-upload Arduino sketch. It shows a live preview of the LCD, and it can play your audio file so you can check the sync before you flash anything.

## Features

- **Input:** paste an `.lrc` file, or tap-sync plain lyrics while the song plays
- **Live preview:** a simulated 16×2 or 20×4 LCD, playing along with an optional audio file
- **Displays:** 16×2 and 20×4, over an I2C backpack or with parallel wiring
- **Line breaks:** long lines wrap to the next row, and lines too long for one screen are split across several screens in time
- **Vietnamese text:** accents are removed automatically (`Đường` → `Duong`), because HD44780 LCDs can't show them
- **Music breaks:** a ♪ custom character shows during instrumental gaps
- **Button:** one push button starts, stops and replays the song
- **Sync offset:** shift every lyric earlier or later in milliseconds
- **Memory check:** estimates flash use and warns when a song won't fit on an Uno or Nano

## Quick start

1. Open `index.html` in a browser. You can also turn on GitHub Pages for this repo to use it online.
2. Enter the song title, then paste timed lyrics or use tap-sync.
3. Choose your display size and wiring.
4. Copy the generated sketch into the Arduino IDE and upload it.
5. Start the song and press the button at the same moment.

## Wiring (Arduino Uno / Nano, I2C)

| LCD backpack | Arduino |
|---|---|
| GND | GND |
| VCC | 5V |
| SDA | A4 |
| SCL | A5 |

Button: digital pin 7 → push button → GND. No resistor is needed, because the sketch uses `INPUT_PULLUP`.

Library: **LiquidCrystal I2C** by Frank de Brabander, from the Library Manager. A parallel LCD uses the built-in `LiquidCrystal` library instead.

## LRC format

```
[ti:Song title]
[ar:Artist]
[00:04.00]First lyric line
[00:08.50]Second lyric line
[00:12.00]
```

A timestamp with no text after it shows the ♪ break screen.

## Example

`examples/Twinkle_Twinkle/` contains a sketch generated from the built-in sample ("Twinkle Twinkle Little Star", which is public domain).

> Song lyrics are usually copyrighted. Generate sketches for your own use, but only commit lyrics that are public domain or that you have the rights to.

## Troubleshooting

- **The screen lights up but shows no text:** turn the contrast potentiometer on the backpack, then try I2C address `0x3F`.
- **The lyrics are early or late:** change the sync offset and upload again.
- **The sketch is too big:** use the 16×2 layout, shorten the song, or use a board with more flash.

## Roadmap

- `esp32` branch: an ESP32 port that shows whatever song your media player is playing
