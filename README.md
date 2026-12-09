# Çay Ocağı

A Pixel-Flow style puzzle about serving Turkish tea.

> 🇹🇷 Demliklerle bardakları doldur, tepsiyi taşırma. Yetişkinlere yönelik, Türk temalı bir bulmaca.

**▶ Play in the browser:** https://cetinkomog.github.io/cay-ocagi/ (best on a phone)

![Çay Ocağı gameplay and visual tutorial](docs/preview.png)

| | |
|---|---|
| Genre | Pixel flow / colour matching |
| Target audience | Adults |
| Levels | 120 (6 cities × 2 districts × 10) |
| Languages | Turkish, English, French |
| Tech | HTML5 Canvas 2D, Web Audio API, vanilla JavaScript |

## How to play

Tap a teapot: it rides the conveyor around the tray and fills every exposed glass of its colour.
- **Double mugs** only fill from a samovar; **coffee cups** only from a copper cezve.
- The waiting tray is small: launch in the wrong order and it overflows.

## Design decisions

- Targeted at **adults** (casual-puzzle audience skews 35+): tension and mastery, no automatic hints after onboarding, statistics screen, large-text option.
- **Daily Brew:** a shared daily level with a Wordle-style shareable result and streak.
- Faster difficulty curve than the other two games; difficulty capped near the top to avoid unfair spikes.

## Technical highlights

- **Zero dependencies.** A single self-contained `index.html` (HTML5 Canvas 2D + Web Audio API). No framework, no build step at runtime, works offline once loaded.
- **Sprite cache renderer.** Every object is baked once into an off-screen canvas at device resolution (`spr(key,w,h,fn)`) and blitted each frame; the per-frame JS draw cost stays under 1 ms.
- **Adaptive resolution.** The game starts at full device pixel ratio and only steps it down if frame time stays above ~21 ms for 4 seconds of play; the decision is remembered per device. Low-memory devices start at DPR 2.
- **Procedural audio.** All music and sound effects are synthesized at runtime (oscillators, filtered noise, a feedback-delay reverb and a compressor). Consecutive correct moves climb a pentatonic scale for that "chain" feeling.
- **Juice.** Hit-stop on completions, CSS-transform screen shake (no redraw cost), particles, squash animations, coin count-up.
- **Deterministic, bot-validated levels.** 120 levels are generated from per-level seeds. A difficulty curve (`Dm/Dh`) ramps progressively with a sawtooth pattern (every 5th level is hard, followed by a breather). Every level was played by an automated "smart" bot and a "random-tap" bot; seeds that the smart bot could not clear were rejected and re-rolled.
- **Adaptive difficulty (DDA).** After repeated losses on the same level, that level is quietly regenerated with a slightly easier configuration.
- **Visual tutorials.** Each new rule is taught with a small animated demo (the item tries the wrong target → ✗, then the right one → ✓) instead of text. An idle-hint hand appears if the player is stuck.
- **Meta systems.** Map with 6 cities × 2 districts, chests, daily gift, win streak, weekly event, cosmetic shop, rank, local analytics and an exportable playtest log.
- **Accessibility.** Colour-blind symbol mode, large-text mode, haptics toggle, bilingual (Turkish / English).
- **Monetization-ready.** Rewarded ads (continue, double coins), frequency-capped interstitials and a "remove ads" purchase behind a bridge interface (`window.AdBridge` / `window.IAPBridge`) for a native wrapper; a web mock is used in the browser.

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Source

The shared engine and build pipeline are in [`source/`](source/) (`python3 source/build.py`).

## Status

Playtesting phase. Next: native Android packaging (Capacitor), real ad/IAP SDKs, new mid-game mechanics.

---

© 2026 Komog Interactive ([@CetinKomog](https://github.com/CetinKomog)). All rights reserved.
