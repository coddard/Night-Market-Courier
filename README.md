# Night Market Courier

[Türkçe](README.tr.md)

A souls-like 2D side-scroller in three acts, drawn in an ink-wash noir style. All three acts are playable now: **I. The Harbour Alley**, **II. The Sunken Pier** and **III. The Lantern Sanctum**.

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

## Act II: The Sunken Pier
Act II unlocks once you clear Act I.
- **Broken pier gaps and the tide:** falling into the dark water costs 34 HP and puts Ren back on the last safe pier edge.
- **Harbour wind gusts:** each gust is announced by a GUST INCOMING warning, faint ink streaks, a rising howl and the wind vane in the corner. A tailwind lets you glide across the wide gaps. Gliding into a headwind uses up stamina 2.6× faster.
- **Fog and darkness zone:** between the two lanterns you can only see a short way around Ren, and enemies move 20% faster.
- **Reflecting projectiles:** a Perfect Guard against an ink bolt sends it back. The bolt then damages and staggers whatever it hits.
- Enemies: Barnacle Crab (its armoured front shrugs off hits, so deflect its claw slam or strike from behind), Drowned Sailor (harpoon lunge with a 0.55 s wind-up) and Gale Wisp (hovers over gaps and shoots ink bolts you can deflect).
- Boss: **The Drowned Bellkeeper**. Phase 1 (100–55% HP) has a bell slam with a 0.6 s warning and a low shockwave you jump or glide over. In Phase 2 the bell cracks. He tolls it to send out rings of shockwaves, then floods the arena floor with a tide surge. Deflecting his bell swing staggers him for 1.8 s.
- New sounds, still all made in code: wind gusts, lapping water and bronze bell tolls.
- Clearing Act II saves `act2_cleared: true` and your Act II high score (`nmc_highscore_act2`). The launcher then shows Act III as Coming Soon.

## Act III: The Lantern Sanctum (finale)
Act III unlocks once you clear Act II.
- **Setting:** a storm-lashed lighthouse wharf with crashing waves, a sweeping, flickering lighthouse beam, and lightning that briefly inverts the ink. It has narrow wharf posts, wind gusts and 2 lantern checkpoints.
- **Elite enemies:**
  - Umbral Hound: lunges twice in a row. Only deflecting the second lunge staggers it.
  - Storm Wisp: fires two ink bolts at a time, and both can be deflected.
  - Hollow Watchman: an armoured lantern-bearer. Hits on its shielded front deal only 40% damage, and it has a heavy overhead sweep with a 0.6 s warning.
- **Final boss: The Lantern Wraith**, with three phases:
  - Phase 1 (100–70% HP): it attacks with shadow claws (0.6 s warning, can be deflected) and sends dark breath waves along the floor.
  - Phase 2 (70–30% HP): it snuffs out the 3 sanctum lanterns, so the arena goes dark and it moves 30% faster. Hitting or deflecting it drops Light Drops. Carry one to a dark lantern to relight it, which staggers the Wraith for 2.5 s.
  - Phase 3 (30–0% HP): its lantern-cage armour shatters into pieces. Shadow hands rise from the floor (jump or glide away) and it fires void bolts you can deflect. Defeating it relights every lantern.
- **Ending:** a short two-panel ink-wash ending with English and Turkish captions, then a Campaign Complete screen with your best score from each act and the combined total.
- **New sounds, still all made in code:** distant thunder, storm wind, the whoosh of lanterns being snuffed out, and a warm dawn chime.
- **Saved progress:** clearing Act III saves `act3_cleared: true`, `nmc_highscore_act3` and `nmc_campaign_total`. The launcher then shows a "Campaign Cleared" badge and all three high scores with their total.

## v1.0 polish
- **Reset progress:** a button on the launcher clears act unlocks, saves and high scores. Your language and sound settings are kept.
- **Touch controls:** on phones and tablets, on-screen buttons appear for move, jump/glide, attack, guard, tea, rest and pause.
- **Faster combo input:** the 3-hit combo now remembers up to two queued presses, so a quick triple-tap always reaches the third hit.
- **More reliable landing:** Ren can no longer fall through the ground on a slow frame.
- **Turkish text:** the Space key is labelled "Boşluk", a typo is fixed, page titles are translated, and the launcher shows unlock hints only on locked acts.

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
- `index.html`: launcher in English and Turkish. Each act unlocks once the previous act is cleared.
- `act1.html`: the complete Act I game in a single file.
- `act2.html`: the complete Act II game in a single file.
- `act3.html`: the complete Act III finale in a single file.
- `.github/workflows/deploy.yml`: publishes the site to GitHub Pages on every push to `main`.

To run it locally, open `index.html`, or start a server with `python3 -m http.server` and go to http://localhost:8000.

## Credits
- Design and code: coddard, built with Perplexity Computer.
- All graphics and audio are procedural and made from scratch. No third-party assets are used, so there is no `CREDITS.txt`.
