# Face in the Game

**Personalized party mini-games that run in your browser. Pick an occasion, upload a few photos, and play as the hero.**

Face in the Game (*Twarz w Grze* in Polish) is a collection of 20 short arcade, board and rhythm games for birthdays, weddings, farewells and office parties. Put your friend's face on the hero, the boss's face on the opponent, and share the setup with a short text code. It works on desktop and mobile.

This is a non-commercial fan project.

> The interface is available in **Polish, Russian and English**. The language is picked from your browser settings and can be switched at any time.

<p align="center">
  <img src="docs/screenshots/game-sky-catcher.png" width="200" alt="Sky Catcher">
  <img src="docs/screenshots/game-chicken-crossing.png" width="200" alt="Chicken Crossing">
  <img src="docs/screenshots/game-deadline-dash.png" width="200" alt="Deadline Dash">
  <img src="docs/screenshots/game-chess.png" width="200" alt="Party Blitz Chess">
</p>

<p align="center"><sub>Screenshots use the Birthday theme and a drawn placeholder face.</sub></p>

## Contents

[How it works](#how-it-works) · [Features](#features) · [Games](#games) · [Getting started](#getting-started) · [Tests and checks](#tests-and-checks) · [Project structure](#project-structure) · [Group leaderboard](#group-leaderboard-setup-optional) · [Music](#music) · [License](#license)

## How it works

1. **Pick an occasion:** Birthday, Wedding, Party, Retirement, Work / Company event, or no theme.
2. **Pick a genre:** Action & combat, Arcade, Casual, Music & rhythm, Duels & puzzles, or all games.
3. **Choose a game** and, optionally, personalize it with photos.
4. **Play**, then share your setup with friends.

<p align="center">
  <img src="docs/screenshots/occasion.png" width="200" alt="Choosing an occasion">
  <img src="docs/screenshots/genre.png" width="200" alt="Choosing a genre">
  <img src="docs/screenshots/catalog.png" width="200" alt="Game catalog">
  <img src="docs/screenshots/crop.png" width="200" alt="Cropping a face photo">
</p>

## Features

- **Occasions and catalog:** choose an occasion and a genre, search games, mark favorites, and see recently played games.
- **Personalization:** use photos for heroes, enemies, obstacles and rewards. Includes a photo gallery with cropping and zoom, and custom texts written separately in Polish, Russian and English.
- **Look and feel:** ready-made color palettes for selected games, interface themes, themed game variants and animated backgrounds.
- **Sound:** volume control, sound effects, background music (pop, disco, electronic or your own MP3 uploads), and spoken praise via the browser's speech synthesis. Games with their own synchronized track use the built-in music.
- **Controls and accessibility:** touch and keyboard controls, large buttons, vibration toggle and a reduced-effects mode. Settings are available from the pause menu.
- **Scores and sharing:** high scores are stored locally on your device. Export and import your setup as a text code. The code contains no photos and no local scores.
- **Privacy:** uploaded photos are stored in your browser's local storage.
- **Groups and shared leaderboards (optional):** client-side Supabase integration with invite links, group member lists and leaderboards per game, difficulty and mode. This needs your own Supabase project and is **not configured by default**.

## Games

Names below are the English titles without an occasion theme. Themes can rename games and change their look.

### Action, arcade and casual

| Game | Description |
|---|---|
| Coop Alarm | Four chutes, one basket: catch the eggs and avoid dangerous items. |
| Chicken Crossing | Guide the chicken across town and dodge the cars. |
| Banquet Defense | Tank battle: defend the cake against enemies and a boss. |
| Party Snake | Swipe to steer a growing snake that eats everything on the table. |
| City on the Run | Top-down: steal cars, take jobs, rob the bank and shake off the police. |
| Deadline Dash | Run, jump over obstacles and outrun the chase. |
| The Boss Is Coming! | Reflex test: tap the good things and avoid the forbidden face. |
| Balloon Flight | Fly between towers and birds. Balloons show your remaining lives. |
| Sky Catcher | Catch the good stuff and dodge the bad. |
| Bullseye Toss | Bounce your face-ball off the walls and knock down targets. |
| Space Blaster | Space shooter with upgrades and a boss. |
| Jump to the Top | Jump from platform to platform up to the clouds. |
| Tile Hopper | Hop across tiles to the rhythm and clear the gaps. |

### Music and rhythm

| Game | Description |
|---|---|
| Dance Floor Rhythm | Catch falling notes in time with the music. |
| Dancing Road | Turn and jump to the music without leaving the road. |
| Circles in Rhythm | Tap each circle when the ring catches up. |
| Dance Floor Echo | Listen to a melody, remember it and play it back. |

### Duels and puzzles

| Game | Description |
|---|---|
| Face-Off Checkers | Against the computer or a second player. Captures are mandatory and kings can fly. |
| Party Blitz Chess | Timed match against the computer or a second player. Threefold repetition is a draw. |
| Tic-Tac-Toe Tournament | Best of three, against the computer or a second player. |

The computer's difficulty in checkers is tuned to keep games approachable.

<p align="center">
  <img src="docs/screenshots/game-starfall.png" width="200" alt="Space Blaster">
  <img src="docs/screenshots/game-rhythm.png" width="200" alt="Dance Floor Rhythm">
  <img src="docs/screenshots/game-city.png" width="200" alt="City on the Run">
  <img src="docs/screenshots/game-defend-the-base.png" width="200" alt="Banquet Defense, Birthday theme">
</p>

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

```bash
npm install
npm run dev
```

Vite prints a local URL; open it in your browser. To build and preview a production version:

```bash
npm run build
npm run preview
```

The React shell is bundled into `dist/index.html` (via `vite-plugin-singlefile`). Game scripts, styles and music from `public/` are copied next to it, so deploy the whole `dist/` folder. The app loads them from `/game/`, so host it at the root of a domain.

### Without Node.js

The `public/` folder also works as a plain static site:

```bash
python -m http.server 8000 --directory public
```

Then open <http://localhost:8000>.

## Tests and checks

The duplicate-key check runs automatically during the build. You can also run the checks manually:

```bash
npm run check:duplicate-keys
npm run build
npx tsc --noEmit
```

The smoke test launches the app in Chromium and walks through every registered game and the key UI scenarios:

```bash
python -m pip install playwright
python -m playwright install chromium
npm run smoke
```

To verify that all Polish / Russian / English translations are complete:

```bash
node tools/check-i18n.cjs
```

## Project structure

| Path | Purpose |
|---|---|
| `src/App.tsx` | React app shell that loads the game scripts. |
| `index.html` | Vite entry point. |
| `public/index.html` | Standalone entry point for static hosting of `public/`. |
| `docs/screenshots/` | Images used in this README. |
| `public/game/core.js` | Catalog, navigation, settings, personalization, scores, import/export. |
| `public/game/manifest.js` | Shared list of game and tool scripts. |
| `public/game/*.js` | Game modules, registered through a shared game API. |
| `public/game/skins*.js`, `occasions.js`, `genres.js`, `custom.js` | Themed variants, occasions, genres and personalization settings. |
| `public/game/i18n-ui.js`, `i18n-en.js` | Interface translations. |
| `public/game/music/` | Music files and rhythm charts. |
| `tools/smoke.py` | Browser smoke tests. |
| `tools/check-duplicate-keys.mjs` | Duplicate-key check for JavaScript objects. |
| `tools/check-i18n.cjs` | Translation completeness check. |
| `tools/make-charts.py` | Generates rhythm charts from the music files. |
| `tools/supabase-group-leaderboard.sql` | Database schema and access policies for group leaderboards. |
| `KONCEPCJA.md` | Original game concept and idea list (in Polish). |

## Group leaderboard setup (optional)

1. Create a [Supabase](https://supabase.com/) project and enable anonymous sign-ins.
2. Run the SQL script `tools/supabase-group-leaderboard.sql`.
3. Put your project URL and **public `anon` key** into `public/game/backend-config.js`.

Never put the `service_role` key in client-side code. More hints are available inside the app and in the SQL file.

## Music

Music files and instructions for updating rhythm charts are described in [`public/game/music/README.md`](public/game/music/README.md).

## License

The source code is released under the [MIT License](LICENSE). The license does not cover the music files in `public/game/music/`.
