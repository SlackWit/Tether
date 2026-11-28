# Tether

A one-button swing game for the browser, built mobile-first. Hold to grab an anchor, let go to fly, and chain swings along a course that never ends.

**Play:** [ADD HOSTED LINK]

> Status: playable prototype. It has had friendly feedback from friends and family only, and it has no analytics yet.

## How to play

| | Mobile | PC |
|---|---|---|
| Grab / release | Touch and hold, then lift | Hold mouse or Space, then release |
| Mute | 🔊 button | 🔊 button or **M** |
| Retry after a fall | Tap | Click or Space |

- **Hold** to grab the nearest anchor ahead and above you. **Release** to fly.
- **Release near the bottom of the swing** for a *perfect*: a speed boost, bonus points and a growing combo.
- The lava floor bounces you back up **twice per run** (two hearts). A combo of 3 gives a heart back.
- **Golden anchors** (high up, risky) pay 50 points and a speed boost.
- **Moving anchors** appear after about 500 m, and **spikes** after about 1,000 m.
- If you hang on without making progress, the rope warns you (about 4 s), frays (about 7 s) and snaps (about 9 s), throwing you forward.

## What it has

- A **daily course** generated from the UTC date, so everyone gets the same course each day.
- A **ghost** of your best run on today's course.
- A **share button** on the result screen: score, distance, best combo, an emoji bar of recent releases and a link.
- A **procedural funk soundtrack** and sound effects, synthesized live with Web Audio. There are no audio files. Music starts with each run and stops when you fall.
- A restrained neon look on the ball, rope and lava.

## How it works

- **Rendering:** one HTML canvas. World units are scaled from screen height, so phones and desktops play the same.
- **Physics:** a fixed 120 Hz timestep, independent of screen refresh rate. While attached, the ball moves on a pendulum arc. On release it flies under simple gravity. On grab, nearly all your speed carries into the next swing.
- **Daily seed:** the UTC date feeds a small seeded random generator (mulberry32). Gameplay never uses `Math.random`.
- **Course generator:** for each new anchor, a simulated player tries 30 release timings from the previous anchor. Gaps it cannot reach are shrunk and retried, and spikes are only placed where a safe path exists. This makes courses very likely to be beatable, but it is not a guarantee: the simulated player starts from rest, moving anchors are checked at their resting position, and the generator stops retrying after 8 attempts.
- **Ghost:** your best run's position is sampled 10 times a second and replayed with interpolation. It stores positions, not inputs.
- **Saving:** best score and ghost are kept per daily seed in `localStorage`. Every read and write is wrapped so the game still loads if storage is blocked, but nothing will persist then.

## Not built yet

Streaks, leaderboards, unlockable skins and trails, weekly modifier courses, home-screen app support (PWA), and analytics.

## Built with AI

The code was written by Claude (Anthropic) from my direction over many rounds. I played each build, decided what to change, and reviewed the results. The music is not AI-generated audio: the code synthesizes it live in the browser. AI is not part of the game itself.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Shivam.
