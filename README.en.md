# Neural Roads

[Open the live site](https://andres-dlt.github.io/carreteras-neuronales/) · [Documentación en español](README.md) · [Portfolio](https://andres-dlt.github.io/?lang=en)

Train simulated drivers on a road you draw and see which strategies survive a new turn.

## Try it

Draw a short bend and leave the track unchanged for several generations. Watch where cars first crash. Then add a tighter bend and compare their progress.

## How it works

Each car feeds sensor readings into a neural network. Selection and mutation carry successful driving behavior into subsequent generations. A route that rewards one steering pattern can produce brittle drivers, which is why a second track matters.

## Verify locally

Use Node 22, run `npm ci` and then `npm test`. Inspect the track and geometry checks before attributing a failed turn to the network.

## Read the source

- [`js/car.js`](js/car.js)
- [`js/network.js`](js/network.js)
- [`js/sim.js`](js/sim.js)
- [`test/`](test/)
