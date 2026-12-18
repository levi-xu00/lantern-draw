# Lantern Draw — Festival Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A complete, original push-your-luck card duel in one static page (`game/index.html`, no build step, no network, no assets).

Six festival nights against **the Keeper**. Each turn you do one thing:

- 🏮 **Play a card from your hand** — safe, but your four hand cards do not refill until the next night
- 🎴 **Draw blind** from the deck — grow your rack and its multiplier, but a 🌬 **Wind** blows every unbanked lantern out
- ✨ **Bank the glow** — collect your rack and end your night before greed ruins you

Then the Keeper moves: they light, draw, bank — and gust your rack when it grows fat.

**Scoring:** lantern values 1–5 in four colours, pairs +3, three of a colour +4, a run of three +5, all times a multiplier that grows with rack size. 🌙 Moon adds +0.5×, 🪔 lamp Oil shields one Wind, 🌬 Wind played from hand gusts half the other rack away, ✂️ paper Scissors snip a lantern from the other rack. First to **100 glow** wins, or lead after night six.

Hand-drawn SVG lantern cards, a canvas night sky with drifting lanterns and fireworks, string lights, synthesized WebAudio chimes/wind/bank arpeggios and a gentle pentatonic music loop, a Cozy/Sharp Keeper, full keyboard play (1–4, D, B, M, H), and a layout that works on a phone.

Serve locally with `node serve.ts`, then open http://localhost:8080.
Hand in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
