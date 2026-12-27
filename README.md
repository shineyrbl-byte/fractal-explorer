# Fractal Explorer

One line of maths. Infinite coast. No map, no hotel.

**Play it: https://shineyrbl-byte.github.io/fractal-explorer/**

![Fractal Explorer](screenshot.png)

## How to play

Tap to go deeper, pull to move, pinch or use the wheel. Five famous places are hidden on the coast of the Mandelbrot set. There are two other coasts and three sets of colours.

## How it works

Every point is calculated in your browser, first roughly and then finely. The tests check known points, the zoom, and that all five places can be found.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
