# Project Overview
Poker Night is a frontend web application built with Vue 3 and Vite designed to manage and display home poker games. It features tools for tracking leaderboards, managing a game timer, displaying chip values, and tracking game statistics and house rules.

## Repository Structure
* `public/` - Static public assets.
* `src/` - The main source directory for the Vue 3 app.
  * `src/assets/` - Image and media assets.
  * `src/components/` - Reusable Vue Single File Components, including layout elements and flipper pages.
  * `src/config/` - Constant definitions, rules, and initial state data for the app.
  * `src/logic/` - Reusable domain logic and composition functions.

## Code Style & Conventions
* Framework: Vue 3.
* Module System: ECMAScript Modules (`"type": "module"`).
* Package Manager: `pnpm`; avoid using `npm` or `yarn`.

## Architecture Notes
The application is a purely client-side Single Page Application driven by Vue 3 and Vite. Major application state and game rules are driven by static configurations located in `src/config/`. Interactive logic is separated into composable functions in `src/logic/` which are consumed by components to drive the UI. The app utilizes flipper-style navigation sections to present differing information like leaderboards, rules, and stats.

## Agent Guardrails
* Only use `pnpm` for interacting with dependencies (never use `npm install`).
* Do not bypass the Vue `<script setup>` paradigm for component creation.
* Avoid making direct edits to the final bundled output; all changes must originate in `src/`.

## Extensibility Hooks
* Configuration files in `src/config/` (like `leaderboard.js` and `houseRules.js`) act as primary data extension points for custom house games.
