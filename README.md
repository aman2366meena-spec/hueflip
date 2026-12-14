# HueFlip

A five-color palette generator by Aman. Keep your favorite colors and shuffle the rest.

![Five swatches from deep indigo to coral](palette.svg)

## Try it

Download the project, unzip it, and open [index.html](index.html) in your browser. It works offline without any setup.

- **Shuffle** creates a new palette. You can also press **Space** when no button has focus.
- **Lock** a color to keep it through future shuffles.
- **Undo** steps back through the last 50 palettes.
- Click a **hex code** to copy one color, or **Copy all** to get all five.

## How it works

HueFlip picks a starting hue, adds nearby hues and two accents from the opposite side of the color wheel, then converts them to hex codes. Each swatch calculates its brightness to choose black or white lettering.

The HTML, CSS and JavaScript live in one file. To change the opening palette, edit the five values in the `colors` array.
