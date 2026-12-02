<p align="center">
  <img src="app-icon.jpg" width="160" alt="Platform Knockout icon">
</p>

<h1 align="center">Platform Knockout</h1>

<p align="center">
  A fast-paced 2.5D platform brawler for mobile — knock your rivals off the map.<br>
  <b>Unity 6 · C# · URP · iOS &amp; Android</b> · <i>in development</i>
</p>

<p align="center">
  <a href="https://youtu.be/twuZNA2B06I"><b>▶ Watch the gameplay video</b></a>
</p>

---

## The game

Chubby, heavily armed heroes fight on floating platforms. Every hit raises the target's damage percentage, and the higher it climbs the further they fly — the last one standing on the map wins.

- **8 heroes** with their own signature weapon, ultimate ability and silhouette
- **18 weapons** dropped from crates (shotguns, snipers, flamethrower, harpoon, rocket launcher…)
- **5 hand-built arenas** — desert oasis, lava cave, ice peak, neon rooftops, ancient arena — each with moving set pieces, weather and its own soundtrack
- **5 modes** — 1v1, 2v2, free-for-all, King of the Hill, training
- Cosmetic economy: legendary skins with custom effects, prestige palettes, daily shop, two currencies and a subscription tier

## Technical highlights

| Area | What I built |
| --- | --- |
| **Deterministic simulation** | Fixed 60 Hz simulation decoupled from rendering, with input packed into per-tick command frames and interpolated presentation — the same game runs identically at 30 or 120 FPS, and the architecture is ready for rollback netcode. |
| **Procedural audio** | All music and most sound effects are synthesized in code (kick/bass/lead/pad synths, reverb, mix-down) on a background thread — five map tracks, three lobby tracks, adaptive layers for sudden death and last-life tension. Zero audio assets for the soundtrack. |
| **Bot AI** | Bots that read the stage, chase or kite based on weapon range, dodge projectiles, recover from off-stage and use abilities — three difficulty levels. |
| **Automated balance testing** | A headless-style test mode that plays hundreds of accelerated 2v2 bot matches and reports win rate per hero, KOs per weapon and match length per map. I used it over several rounds to rebalance the roster (e.g. one hero went from 83% to 53% win rate). |
| **Mobile performance** | Static map geometry merging (≈440 → 220 draw calls), quality tiers, effect budgets, and a memory-leak fix found through long test runs (runtime materials leaking per round). |
| **Robustness** | Crash guards around the main loops, safe save on app pause/background, dev shortcuts stripped from release builds. |
| **Game feel** | Hit-stop, slow-motion KOs, screen shake, combo counter, danger vignette, a full particle/VFX system for hits, knockouts and legendary skins. |
| **UI** | The entire interface — menus, shop, character showcase, HUD, touch controls — is drawn in code with Unity IMGUI and a custom UI kit. |

## Screenshots

<p align="center">
  <img src="screen-1.png" width="45%"> <img src="screen-2.png" width="45%">
</p>
<p align="center">
  <img src="screen-3.png" width="45%"> <img src="screen-4.png" width="45%">
</p>

## Roadmap

- [x] Core gameplay, heroes, weapons, maps and modes
- [x] Economy, cosmetics, progression
- [x] Balance pass with automated bot matches
- [ ] Online multiplayer (Unity Relay + rollback netcode)
- [ ] Cloud save, in-app purchases, analytics
- [ ] App Store / Google Play release

---

*Source code is private. Built by **Muhammed Bera Çakallı** — [GitHub](https://github.com/muhammedberacakalli) · contact on request.*
