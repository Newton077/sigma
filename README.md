# sigma

A small graph-visualization playground built with [sigma.js](https://www.sigmajs.org/),
[graphology](https://graphology.github.io/) and WebGL.

It renders a sample social graph (people, cities, foods) to experiment with:

- Force-directed layout running in a web worker (`graphology-layout-force/worker`)
- Image nodes for people and cities (`@sigma/node-image`)
- A custom GLSL node program for gradient nodes (`node-gradient` + vertex/fragment shaders)

## Stack

TypeScript, Vite, sigma.js, graphology, GLSL.

## Run

```bash
npm install
npm run dev
```

## Status

Experiment. The sample graph lives in `src/index.ts` — replace it with your own data.
