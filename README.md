# Lantern Harbor — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Judy1028/bounty-hunter/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Judy1028/bounty-hunter/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

> Before submitting, replace `Judy1028` / `bounty-hunter` above with the GitHub owner and
> repository name, and `{referral_code}` below with the account's referral code.

A cozy spot-the-difference game set in a lantern-lit harbor. Two near-identical
pictures sit side by side; **8 differences** hide in each level. Click either
picture to mark one — found differences get a glowing ring on both sides, and
the big counter tracks how many are still hiding.

## How to play

- **3 levels** — Dusk Arrival, Morning Market, Festival Night — each with its
  own palette and its own set of 8 differences (a sun that turned into a moon,
  a dock cat that wandered off, a leaping fish, …).
- Click a difference on **either** picture. Correct: +100 and a ring on both
  panels. Wrong: −15, a red ✕ and a shake.
- **Hint** (3 per level, −30) pulses a dashed ring over one hiding spot.
- Timer, score with time bonus, 1–3 star rating, confetti and original
  WebAudio chimes on completion. Sound can be muted.
- Keyboard: `H` hint, `R` restart, `N` next level after a win.

## Run it

No build step, no network requests, no dependencies. Either open
`game/index.html` directly in a desktop browser, or serve the folder:

```sh
node serve.ts
# then open http://localhost:8080
```

To produce the make.fun hand-in (`game/`, `screenshots/`, `dossier.json`)
with Node 22.18+:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it was built

Built by an AI agent (Muse, Muse Spark) for make.fun's
"Make the best spot the difference game" bounty. Every picture is original
art drawn procedurally as SVG by the game's own code — there are no image
files, fonts, libraries or sounds from anywhere else; the chimes are
synthesized with WebAudio. `vendor/makefun-game.ts` is make.fun's kit library,
copied unchanged, and `main.ts` hands the entry in through it.

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
