# Tic Tac Pray

A simple game of tic-tac-toe made with React, built in 2017. You play X against a computer opponent that picks a random open square about a second after your move. The board is drawn on a canvas with Konva and sized to 80% of the smaller window dimension.

## Status

Hobby project from 2017, not maintained. It was deployed to Heroku at tic-tac-pray.herokuapp.com; that deployment is likely gone, since Heroku ended free dynos in 2022.

The app also has a `/profile` page and the beginnings of Auth0 login and a Graphcool (Relay) backend for saving games, but these were never wired up: the profile shows placeholder games, and Graphcool has since shut down.

## Stack

- React 15, React Router 3, Material-UI 0.18, styled-components
- Konva / react-konva for the board
- Ejected Create React App setup (Webpack 2, Babel 6, Jest 20) in `config/` and `scripts/`
- Yarn (`yarn.lock`)

## Setup

The 2017 toolchain needs an old Node.js (Node 8 is the safest bet).

```sh
yarn install
```

## Run

```sh
yarn start   # dev server
yarn build   # production build into build/
```

Both scripts set `GRAPHQL_ENDPOINT` inline in `package.json`. Nothing in the game itself uses it.

## Tests

`yarn test` starts Jest in watch mode, but there are no test files in `src/`.

## Deploy

`static.json` serves `build/` and sends every route to `index.html`, the config used by Heroku's static buildpack.

## Project layout

| Path | What it holds |
| --- | --- |
| `src/containers/TicTacPray.js` | Game board, moves, win check and the random computer player |
| `src/containers/Profile.js` | Profile page with placeholder game history |
| `src/containers/Template.js`, `src/components/NavDrawer.js` | Page shell and navigation drawer |
| `src/routes/index.js` | Routes: `/` (game) and `/profile` |
| `src/styled/` | styled-components styles |
| `src/config/endpoints.js`, `src/utils/auth.js` | Unused Graphcool endpoint and Auth0 settings |
