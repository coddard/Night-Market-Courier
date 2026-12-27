# Night Market Courier

[Türkçe](README.tr.md)

A souls-like 2D side-scroller in three acts, drawn in an ink-wash noir style. **Act I: The Harbour Alley** is playable now.

**Live demo:** https://coddard.github.io/Night-Market-Courier/

You play Ren, a courier in a yellow raincoat, in a rainy harbour night market. Ren's red umbrella is a weapon, a shield and a glider.

## Features
- 3-hit umbrella combo, guard, and **Perfect Guard (Deflect)**: press Guard within 0.18 s before a hit. It blocks all damage, costs no stamina and staggers the enemy for 1.5 s.
- One stamina bar shared by attacks, guarding and gliding. Running out leaves you exhausted for 1.2 s.
- 3 Warm Teas for healing. 2 lantern checkpoints: lighting one restores HP and tea, saves your progress and brings enemies back.
- When you die, your Light Shards drop where you fell. You get one chance to pick them up again.
- Enemies: Shadow Rat (fast lunge), Armored Toad (telegraphed jump slam), Lantern Stalker (ambushes you outside lantern light).
- Boss: **The Butcher of Scales**. He has 2 phases, 0.6 s wind-up warnings, and 4 armor pieces in Phase 2 that you can break.
- All art and sound are made in code with Canvas and Web Audio. There are no image or audio files.
- English and Turkish text (one `i18n` dictionary). Your language, high score and `act1_cleared: true` are saved in `localStorage`.

## Controls
| Key | Action |
|---|---|
| A / D or ← / → | Move |
| Space | Jump, hold to glide |
| J / Z | Umbrella combo |
| K / X | Guard (tap just before a hit to Deflect) |
| H / C | Warm Tea |
| E | Rest at a lit lantern |
| Esc / P | Pause |
| M | Mute |

## Files
- `index.html`: launcher in English and Turkish. Act II and Act III unlock once the previous act is cleared.
- `act1.html`: the complete Act I game in a single file.
- `.github/workflows/deploy.yml`: publishes the site to GitHub Pages on every push to `main`.

To run it locally, open `index.html`, or start a server with `python3 -m http.server` and go to http://localhost:8000.

## Credits
- Design and code: coddard, built with Perplexity Computer.
- All graphics and audio are procedural and made from scratch. No third-party assets are used, so there is no `CREDITS.txt`.
