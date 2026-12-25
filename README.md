# ASCII butterfly sakura

An animation drawn entirely in letters. Glass-winged butterflies fly to a cherry blossom bouquet in front of a full moon, and each one turns into a flower where it lands. Later, some of the flowers lift off as butterflies again.

<img src="preview.jpg" width="360" alt="A pink cherry blossom bouquet with a blue satin bow, in front of a full moon, drawn in coloured letters">

## Run it

Download `index.html` and open it in a browser. There is nothing to install. Tap or click for a gust of petals. The button pauses it.

`moonlit-butterfly-sakura.mp4` is a 20-second vertical loop (1080x1920, no sound).

## Change it

The settings are at the top of the script in `index.html`:

- `SILK`: the ribbon colour
- `PETAL`: the blossom colours, from centre to tip
- `BLOSSOMS`: how many flowers there are
- `DETAIL`: how small the letters are (higher is finer)
- `RAMP`: the letters used, from dark to bright
- `LOOP`: seconds before the scene repeats

## How it works

The petals are 3D surfaces shaded once at the start. Each frame is painted small and in colour, then a WebGL shader swaps every cell for a letter of matching brightness and adds a glow.

## Credit

Inspired by the subjects of Halil Çolak's [Moonlit Sakura and Butterfly Blossoms](https://halilcolak.com/en/kaynak-kodlar). The code and artwork here are original.
