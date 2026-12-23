# 时光邮局 · Time Post Office

▶ **Play now:** https://meganho456.github.io/time-post-office/

A cozy incremental sorting game: sort letters from the 1920s, 1960s, 1990s and the future, earn stamps, upgrade your post office, and occasionally discover a sealed letter with no date — open it to collect a story fragment.

**Core loop (30 seconds):** sort correctly → combo grows → earn stamps → buy upgrades (faster hands, auto-sorter, bigger bag, magnifier) → sort faster → find rarer sealed letters.

**Split-expectation hook** (the Lost Bitcoin USB lesson): finding a sealed letter and opening it are two separate beats. The reveal — a one-line story, a keepsake, a bonus — is the moment players screenshot and share.

## Play the prototype
Open `index.html` in any browser. No build step, no dependencies, progress saves in localStorage.

## Why this concept
- WeChat mini-games: 500M+ MAU; casual IAA players are ~60% female, 35+ is the fastest-growing segment. Cozy, nostalgic, one-thumb, shareable postcards fit that audience better than another match-3 / screw / water-sort clone.
- App Store: hybrid-casual puzzle is the growth segment; pure hypercasual ad-only economics no longer work. This design has meta-progression (upgrades, collection album, daily letter) from day one.
- Solo/AI-buildable: paper-and-stamps art direction = CSS shapes + emoji-free icon set later; no 3D, no physics, tiny package (WeChat main package cap ~4MB).

## Roadmap
1. **Prototype (this repo):** playable web version, tune numbers by playtesting.
2. **WeChat 小游戏 (IAA / ads only):** port core loop to Canvas (no DOM in WeChat runtime), pure-Chinese title, individual developer account, mini-game filing. No IAP without a game publication number （版号）.
3. **App Store:** wrap with Capacitor or rebuild in SwiftUI; $0.99–2.99 premium or free + cosmetic stamp packs. Needs Apple Developer account ($99/yr).
4. **Social layer:** daily letter seed shared to friends; "help me deliver" friend assist; postcard sharing.

## Design notes
See `DESIGN.md` for concepts considered, economy math, and monetization.

## v0.2 — guessing + world
Playtest change: the stamp year is now smudged out. Read each letter's clue — a tomb in Egypt, a Tamagotchi in Japan, 粮票 in China — guess the era (1920s / 1960s / 1990s / Future), learn the fact, and collect passport stamps for places you get right. "Ask Grandma" removes one wrong era for 10 stamps.

## v0.3 — 200-clue bank
The clue bank (`clues.json`, embedded in `index.html`) now holds 200 clues: 51× 1920s, 54× 1960s, 62× 1990s, 33× Future — world + China, across history, geography (including place-name changes), culture, science and daily life, each with category and difficulty. Facts were drafted in batches and spot-verified (rename years, launch years) before merging; duplicates removed.
