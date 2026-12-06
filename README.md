# Road Manners

An endless arcade driving game for the browser. Drive fast through three-lane traffic, spot drivers who break the rules, and punish them with a punch, a kick or a gun, all while dodging crashes and chaining combos for a higher score.

Plays on desktop and mobile. The default language is Persian (Farsi), with English available from the settings menu.

## Gameplay

**The loop:** drive fast → spot offenders → smash and blast → build combos.

You drive the lime-green car down a three-lane highway. Traffic gets faster and heavier the longer you survive. Every offender is marked with an icon above their car, and an amber warning appears just before they make their move.

### Offenses

| Offense | What it is |
| --- | --- |
| Line riding | Driving on the lane line |
| Slow in fast lane | Crawling in the left lane |
| Right-side pass | Overtaking on the right |
| Cut-in | Cutting in close in front of you |
| Sudden turn | Changing lane abruptly |
| Brake check | Slamming on the brakes |
| Speeding | Racing past at illegal speed |

Hitting a well-behaved driver costs you health, so check the icon before you attack.

### Attacks

| Attack | Range | Notes |
| --- | --- | --- |
| Punch | Close | Hits one car |
| Knock | Medium | Shoves nearby offenders |
| Gun | Long | Explosive, worth more points |

Higher speed means longer attack reach. Auto-aim marks the current target with a red ring.

### Scoring and survival

- Hitting offenders and making near misses at high speed builds a timed **combo multiplier**.
- Consecutive hits earn **streak bonuses**. The streak is lost if you stay at minimum speed or go too long between hits.
- Crashes and hitting innocent drivers cost **health**.
- A **daily challenge** asks you to hit a specific offense a set number of times for bonus points.

### Power-ups

| Power-up | Effect |
| --- | --- |
| Ghost | Phase through traffic and obstacles |
| Auto Attack | Automatically hits nearby offenders |
| Nitro | Speed boost, and you can ram offenders for points |
| Heart | Restores health |

### Environments

Five scenic roads, selectable from the start screen:

- River Bridge
- Snowy Road
- Desert
- Ocean and Beach
- Mountain Pass

## Controls

**Desktop**

| Key | Action |
| --- | --- |
| `W` / `↑` | Speed up |
| `S` / `↓` | Brake |
| `A` / `←` | Steer left |
| `D` / `→` | Steer right |
| `1` / `2` / `3` | Select Punch / Knock / Gun |
| `Shift` / `Q` | Cycle attacks forward / backward |
| `Space` or click | Fire |
| `Esc` | Pause |

**Mobile**

- Choose between a **steering bar** (hold to accelerate, slide sideways to steer, drag down to brake) or a **joystick** in Settings.
- Tap the attack buttons to fire.

A built-in tutorial runs the first time a new player registers.

## Features

- Three-lane endless driving with a speed curve that ramps up over time
- Seven traffic offenses, three attacks and four power-ups
- Five environments
- Daily challenge
- Online leaderboard with player accounts (name and password), with local-only play when the server is unreachable
- Music and sound-effect volume sliders
- Persian and English UI, with right-to-left layout for Persian
- Reduced-motion support

## Project structure

| File | Purpose |
| --- | --- |
| `lane-break-edge.js` | Edge build: serves the game page and the leaderboard API from one script |
| `lane-break.html` | Standalone local build for offline testing (if included in your repository) |

The game was originally called Lane Break, which is why file names and internal keys still use `lane-break`.

## Running the edge build

The edge script is a single module exporting a `fetch` handler, so it can run on any edge/worker platform that supports this format (it is hosted on ArvanCloud Edge).

1. Create a Redis database on [Upstash](https://upstash.com/) and copy its REST URL and token.
2. Open `lane-break-edge.js` and fill in `REDIS_CONFIG` at the top of the file:

   ```js
   const REDIS_CONFIG = {
     "url": "https://YOUR-DATABASE.upstash.io",
     "token": "YOUR_TOKEN"
   };
   ```

3. Deploy the script to your edge platform. Opening the root URL (`/`) serves the game.

> **Keep the file private after adding the token, and never commit it to a public repository.** Consider keeping the committed version empty and filling in the token only at deploy time.

If the Redis details are missing or unreachable, the game still works as a local, unranked practice session.

### API

| Route | Method | Purpose |
| --- | --- | --- |
| `/api/players` | POST | Register or sign in a player |
| `/api/scores` | POST | Submit a score |
| `/api/leaderboard` | GET | Fetch the top scores |
| `/api/rank` | GET | Fetch the current player's rank |

## Configuration and balancing

All gameplay tuning lives in the `GAME_CONFIG` object at the top of `lane-break-edge.js`: speeds, damage, scoring, combo rules, traffic density, power-up timings, camera and more. Edit the values there and redeploy, with no other code changes needed.

## Languages

The default language is Persian. Players can switch to English from the settings menu, and their choice is saved in the browser. The game name is displayed as "Road Manners" in both languages.

## Browser support

Any modern browser with HTML5 Canvas and Web Audio support, on desktop or mobile.

## Credits

Created by Maryam.

## License

Add your license here.
