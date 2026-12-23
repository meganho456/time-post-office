# Game concepts & design — Dec 23, 2026

Basis: Evon's article on Lost Bitcoin (solo dev + AI, incremental loop, split-expectation reveals) + 2026 market data.

## What to avoid (saturated)
Match-3, water sort, screw puzzles, merge-restaurant, zombie tower defense, Three Kingdoms SLG, scrapyard digging (Lost Bitcoin clones). Top WeChat charts are dominated by these; a clone has no discovery path without ad spend.

## Five original-ish concepts scored
| Concept | Hook | WeChat fit | App Store fit | Solo build |
|---|---|---|---|---|
| **时光邮局 Time Post Office** ⭐ | Sort letters by era, open sealed mystery letters, collect story fragments | Cozy/nostalgia for female + 35+ players; share postcards | Hybrid-casual puzzle + collection meta | Easy: 2D, text-driven |
| 声波考古 Sound Archaeology | Identify buried objects by pitch/tone, dig in layers (uses Megan's TableTalk audio background) | Novel, but audio-first is risky in muted play | Distinctive, accessibility angle | Medium |
| 一平方米阳台 One-Square-Metre Balcony | Idle ecosystem: sun, rain, bugs, birds visit your balcony | Healing/idle, very shareable screenshots | Cozy idle niche | Easy-medium |
| 奶奶的菜园账本 Grandma's Garden Ledger | Plant + sell at fluctuating market prices (Megan's CS+Econ angle) | Silver-economy friendly | Farming is crowded | Medium (economy balancing) |
| 牙齿小镇 Tooth Town | Cute tooth characters, clean/upgrade a clinic (family dental expertise) | Parents/kids, educational | Dentist games exist; IP could differentiate | Medium (art-heavy) |

**Recommendation: 时光邮局.** Cheapest art (paper, stamps, postmarks), strongest share moment (opening a sealed letter), text content AI can draft and a human can curate, and it is not a clone of anything charting.

## Economy (prototype v1)
- Correct sort: base 1 stamp × combo multiplier (up to ×3 at 20 streak).
- Upgrades cost ×1.65 per level; first upgrade at ~20 stamps ≈ 1 minute in.
- Sealed letter: ~12% chance per correct sort, +25–100 stamps + story fragment.
- Auto-sorter gives idle income — the "come back later" hook.
- Tune by playtest: time-to-first-upgrade, time-to-first-sealed-letter (<90s), session length target 3–5 min.

## Monetization reality check
- **WeChat:** ads-only (IAA) path for an individual developer; IAP requires a game publication number （版号） + software copyright, effectively company-only. Pure-Chinese title avoids triggering software-copyright requirement for IAA. Expect filing + review measured in weeks.
- **App Store:** Apple Developer $99/yr; premium or free+cosmetics. No China 版号 needed outside mainland storefront.
- **Steam** is also viable later (Lost Bitcoin path) if the game grows a desktop-sized meta layer.

## AI workflow (per the article)
AI drafts: level/letter content, story fragments, economy simulations, code.
Human decides: art direction (warm paper, postmark reds), feel (timing, sound, vibration), final numbers after playtesting.

## v0.2 — guessing + world (Dec 23, 2026 playtest)
Evon's playtest verdict: guessing the era from clues is more fun than matching a visible stamp, and the clue bank should be international — geography + history.
- Core verb changed: stamp year is smudged out; the letter's clue (event, invention, fashion, place-name, daily life) pins era + place. Explanation after every guess teaches the fact.
- Era × region matrix: China bank for WeChat, world bank for App Store, one engine, content packs per market.
- Passport meta: correct guesses collect place stamps; unlock routes (China → Japan → Europe → Americas → world).
- Hints as upgrades/ads: "Ask Grandma" removes one wrong era (10 stamps in prototype; rewarded-ad slot on WeChat).
- Daily World Letter: one shared clue/day for family score comparison in WeChat.
- Fact pipeline: every clue carries era + place + year in its explanation; AI drafts, human verifies year/place/source before shipping. Avoid disputed politics.

## v0.3 — clue bank at 200 (Dec 23, 2026)
Merged three drafted batches (1920s/60s world; 1990s world + China; future + place-names + food/sport/music/transport) with the original 31. Eight semantic duplicates removed and replaced. Final: 200 clues (1920s 51, 1960s 54, 1990s 62, Future 33) in `clues.json` with cat/d fields. Before WeChat submission, filter the bank for that market (pure-Chinese UI pack) and re-verify every clue's year/place against a source list.
