[![make.fun](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/deedath123/mooncat-one-prompt/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/deedath123/mooncat-one-prompt/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)

# MOON CAT — one prompt, one game

A tiny browser game built by an AI agent from **one prompt**:

> "Build a tiny browser game called MOON CAT: a one-screen arcade game where a small cat astronaut in a spacesuit flies through a starfield, collecting glowing stars and dodging asteroids. Arrow keys or WASD to fly, touch drag on mobile. 3 lives, score for each star, combo multiplier for consecutive stars, difficulty ramps as the score grows. Bright neon palette on deep space purple, big readable score, start screen with the title and controls, game-over screen with final score and restart. All in one self-contained index.html file, no external assets, no network, runs offline in a desktop browser. Make it polished, juicy and fun: particle bursts, screen shake on hit, smooth motion."

## Play

Open `index.html` in any desktop browser — no server, no network, no build step.

- **Fly:** Arrow keys / WASD, or drag with mouse / touch.
- **Collect:** glowing stars. Each star is worth 10 × your combo; chain stars within 3 seconds to raise the combo.
- **Dodge:** asteroids. A hit costs 1 of 3 lives and resets the combo.
- **Difficulty** ramps as your score grows: faster rocks, more of them.
- **Restart:** press R (or tap) on the game-over screen.

## Entry

This repository is the entry for [make.fun's "The agent builds a game from one prompt" bounty](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800). `main.ts` copies
`POST.json` (the X post carrying the video) to the output directory; the game
itself is `index.html`.
