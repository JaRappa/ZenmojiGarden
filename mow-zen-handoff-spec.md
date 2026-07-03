# Mow Zen 🚜 — Developer Handoff Specification

**Version:** 1.0 · **Status:** Ready for implementation · **Target:** Playable browser game, single HTML/JS bundle

---

## 1. Product Summary

Mow Zen is a single-player browser game where the player steers an auto-moving lawn mower (🚜) across a tile grid of grass emojis, transforming messy lawn into clean mowed stripes. The core pleasure is *clearing and transformation*, not combat. Success metric for the prototype: a first-time player understands the game within 5 seconds and completes Level 1 without instructions.

**Design pillars (tiebreakers for all decisions):**
1. **Satisfying over challenging** — when in doubt, make it feel better, not harder.
2. **One input** — direction changes only. Never add a second control to the core loop.
3. **Readable at a glance** — every tile state must be distinguishable in a 32px cell.

---

## 2. Tech Stack & Constraints

| Concern | Decision |
|---|---|
| Hosting | **GitHub Pages** (static). Everything in v1 is client-side — no server required to launch. Serve from `/docs` on `main` (simplest) or a `gh-pages` branch via Actions. All paths **relative** (`./levels.js`, not `/levels.js`) because Pages serves under `/repo-name/`. |
| Backend | **None for v1.** AWS Lambda (+ API Gateway + DynamoDB) is reserved for v1.1 features that genuinely need a server: global leaderboards and cross-device cloud saves. See §16. Do not add a backend for anything achievable client-side. |
| Runtime | Vanilla JS or React (single file). No build step required. |
| Rendering | DOM grid of emoji `<span>`s inside absolutely-positioned cells. Canvas is **not** required for v1; DOM is sufficient at ≤ 20×20 grids. |
| Grid size | Levels range 8×8 to 16×12. Cell size = `min(64px, floor(min(vw,vh·0.8) / gridMax))`. |
| Tick rate | Fixed logic tick. Mower advances 1 tile per tick. Base tick = **340ms**, decreasing per level to floor of 220ms. Use `setInterval` decoupled from rendering; animate movement with CSS transitions matching tick duration. |
| Input | Arrow keys / WASD (desktop); **touch is first-class** — swipe-anywhere + ghost D-pad, full spec in §5.1. All sources feed the same 1-tick input queue (max 1) applied on the next tick — critical for fairness at corners. |
| Persistence | `localStorage` under key `mowzen_v1`: `{unlockedLevel, coins, cosmetics, bestScores, meadow}`. Available since Pages is a real origin. Wrap in try/catch (private-browsing modes can throw); on failure, run in-memory and hide the Meadow (§11). |
| Audio | WebAudio API, synthesized tones only (no assets). Must be initialized on first user gesture. |
| No external assets | All graphics are emoji + CSS. No images, no fonts beyond system emoji font. Keeps the Pages deploy a handful of static files. |

---

## 3. Game States (state machine)

```
TITLE → LEVEL_SELECT → PLAYING ⇄ PAUSED
   ↓          ↓            ↓
 MEADOW ←──────┘     LEVEL_COMPLETE → (next) PLAYING | LEVEL_SELECT
                           ↓
                     LEVEL_FAILED  → (retry) PLAYING | LEVEL_SELECT
```

- **PLAYING → PAUSED:** Esc/P or tab blur (`visibilitychange`). Timer and ticks freeze.
- **LEVEL_COMPLETE:** triggered when `mowedCount === mowableCount`.
- **LEVEL_FAILED:** **Rush Hour only** (fuel out). **Zen mode has no fail state whatsoever** — see §7.1 for how "stuck" is handled without failing.
- **MEADOW:** the idle mode (§11), reachable from Title and Level Select via a persistent 🏡 button.

---

## 4. Tile System

Every cell holds exactly one tile object: `{ type, mowed: bool, passes: int }`.

| Type | Emoji (unmowed) | Emoji (mowed) | Passable | Rules |
|---|---|---|---|---|
| `grass` | 🌱 🌿 🍀 (random per cell, cosmetic only) | striped `🟩`/`🟢` background, no emoji | ✅ | 1 pass to mow. Counts toward completion. |
| `overgrown` | 🌵 | → becomes `grass` 🌱 after pass 1 | ✅ | Needs **2 total passes**. Counts toward completion. |
| `flower` | 🌻 or 🌷 | ☠️ 🥀 if run over | ✅ | Should NOT be mowed. Running one over = −50 pts and breaks combo. Does not count toward completion. |
| `rock` | 🪨 | n/a | ❌ | Impassable. Mower cannot enter; attempting to turn into it is ignored (see §5 input rules). |
| `furniture` | 🛝 ⛱️ 🪑 | n/a | ❌ | Identical to rock, cosmetic variety. |
| `mowed` | — | alternating light/dark green | ✅ | Re-entering breaks combo (no point penalty in Zen mode). |
| `fuel` | ⛽ | disappears on pickup | ✅ | Rush Hour mode only. +8 seconds. Sits on top of a grass tile; mowing collects both. |

**Stripe rendering rule:** mowed tile background alternates by **row parity of the direction the mower was traveling** when it mowed the tile: horizontal travel → stripe color A/B by row; vertical travel → by column. Simplification accepted for v1: alternate purely by row index (looks 90% as good, far simpler). Ship the simplification.

**Caterpillar 🐛 (levels 8+):** an entity, not a tile. Moves 1 tile every 3 ticks along a random walk over *mowed* tiles only. Every 6 ticks, converts its current mowed tile back to `grass` (decrement `mowedCount`). Cannot regrow the tile the mower currently occupies or its 4 neighbors. Max 1 caterpillar per level in v1.

---

## 5. Movement & Input Rules (exact)

1. Mower has `position {x,y}` and `direction ∈ {up,down,left,right}`.
2. Each tick: apply queued input (if legal), then move 1 tile in `direction`.
3. An input is **illegal and discarded** if it is (a) a 180° reversal, or (b) turns into an impassable tile or wall. On discard, flash the mower cell border red for 1 tick (feedback, no penalty).
4. If the tile *ahead* is impassable and no legal queued input exists, the mower **stops** (idles in place, engine sound softens). It resumes on the next legal input. This makes the game forgiving — no wall-death.
5. Entering a tile immediately resolves it: mow grass, decrement overgrown, squash flower, collect fuel.

### 5.1 Touch Input (phones & tablets — first-class, not a port)

Two input methods ship **simultaneously**; both feed the same 1-slot queue as the keyboard:

**A. Swipe-anywhere (primary).** The entire viewport is the swipe surface — never require swiping on the mower or the board. Use Pointer Events (`pointerdown/move/up`), not touch events. A swipe registers on the **first** of: 24px of travel on the dominant axis (fires during the gesture — don't wait for finger-up, that adds ~100ms of felt lag) or pointer-up after ≥ 16px. Dominant axis wins ties; diagonal swipes resolve to whichever axis has more travel. After a swipe registers, further travel in the *same* gesture can register **one more** direction change if the finger moves 24px on a new axis — this makes fast L-shaped corner swipes feel magical instead of dropped.

**B. Ghost D-pad (secondary, always available).** Four translucent chevron buttons (‹ › ˄ ˅) docked to the bottom corners in a split layout — left/right pair bottom-left, up/down pair bottom-right (thumb-reachable one-handed on phones; both-thumbs on tablets). 15% opacity idle, 40% while touched. Each button ≥ **56×56px** hit area regardless of visual size. Tablets in landscape: pad docks to the right edge only. A settings toggle can hide it for purist swipers.

**Hard requirements (the fiddly stuff that makes touch feel good):**
- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` and **no** `user-scalable=no` (accessibility) — instead kill double-tap zoom via `touch-action: manipulation` on `<body>` and `touch-action: none` on the game surface.
- Disable text selection & long-press callouts on all game elements: `user-select: none; -webkit-user-select: none; -webkit-touch-callout: none;` — emoji are text and iOS *will* pop the magnifier mid-game otherwise.
- Prevent pull-to-refresh and overscroll bounce during play: `overscroll-behavior: none` on the game container.
- Respect notches/home bars: pad HUD and D-pad with `env(safe-area-inset-*)`.
- Haptics: `navigator.vibrate(10)` on each mow, `(30)` on flower squash, short pattern on level complete. Feature-detect; iOS Safari lacks it — degrade silently.
- Pointer listeners registered non-passive **only** on the game surface so `preventDefault()` works; everything else passive for scroll performance.
- Portrait is the design target on phones (board above, D-pad zone below); landscape targets tablets. Both must be playable — the cell-size formula in §2 already adapts.
- No hover-dependent UI anywhere (buttons show pressed states, not hover states).

**Latency budget:** touch → queued input in < 30ms; the 24px early-fire rule is what buys this. Test by logging `performance.now()` deltas.

---

## 6. Scoring, Combo & Star Rating

- **Base:** +10 per newly mowed tile (final pass of overgrown also +10; its first pass +5).
- **Combo:** consecutive newly-mowed tiles without (a) entering an already-mowed tile or (b) squashing a flower. Combo multiplier = `1 + floor(combo / 5) * 0.5`, capped at ×4. Display combo counter only when ≥ 3 (avoid UI noise).
- **Flower penalty:** −50, combo reset, sad tone.
- **Efficiency:** `efficiency = mowableCount / totalTilesEntered` (1.0 is perfect).
- **Stars:** ⭐ complete · ⭐⭐ efficiency ≥ 0.75 and ≤ 1 flower squashed · ⭐⭐⭐ efficiency ≥ 0.9 and 0 flowers.
- **Coins:** `floor(score / 100)` + 10 per star, granted on completion.

---

## 7. Edge Cases (must handle — this is the "rock solid" list)

1. **Trapped mower (Zen — never a fail):** if the mower idles 2 seconds with no legal move, a 🚁 airlift animation lifts it (600ms) and drops it on the nearest unmowed passable tile, facing an open direction. No penalty except combo reset. Playful sound, small "Airlifted!" toast. In **Rush Hour**, the airlift also happens but costs 3 seconds of fuel — the clock is the only fail condition in the game.
2. **Input spam:** queue holds exactly 1 input; newest replaces queued. Prevents buffered zig-zag chaos.
3. **Swipe vs. scroll on mobile:** superseded by §5.1 — swipe surface is the whole viewport during PLAYING only; menus scroll normally. On entering PLAYING, enable the non-passive pointer capture; on leaving, remove it so menu scrolling isn't hijacked.
4. **Emoji rendering variance:** test on Windows (Segoe UI Emoji), macOS/iOS (Apple Color Emoji), Android (Noto). Never rely on emoji color for game-critical distinction — passability must also be inferable from category (objects vs. plants). Set `font-family: "Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif`.
5. **Tab blur mid-tick:** pause on `visibilitychange`; never let `setInterval` accumulate while hidden.
6. **Resize/rotation:** recompute cell size on `resize`; game state is grid-based so nothing else changes.
7. **Level 100% check with caterpillar:** completion checks run *after* every mow AND after every caterpillar regrow (regrow can un-complete only if it fires in the same tick — resolve mower first, then caterpillar, then check completion; a completed level is locked in immediately).
8. **Reduced motion:** respect `prefers-reduced-motion` — disable particle bursts and camera pan, keep instant tile state changes.
9. **Audio autoplay policy:** create `AudioContext` lazily on first keydown/touch; game must be fully playable muted.

---

## 8. Level Data Format

Levels are ASCII maps, one char per tile — trivially authorable and diffable:

```
LEGEND: . grass  # rock  F flower  O overgrown  U furniture  G fuel  M mower-start(direction in meta)

{
  "id": 3,
  "name": "Flower Bed",
  "grid": [
    "..........",
    "..F....F..",
    "..#....#..",
    "M.........",
    "..O..O....",
    ".........."
  ],
  "mowerDir": "right",
  "tickMs": 320,
  "mode": "zen",          // "zen" | "rush"
  "rushSeconds": null,     // only for rush
  "caterpillar": false
}
```

**Ship 10 levels.** L1: empty 8×8 rectangle (pure tutorial-by-play). L2: rocks. L3: flowers. L4: overgrown. L5: mixed. L6: island shapes. L7: spiral. L8: caterpillar intro. L9: Rush Hour intro (fuel + 60s). L10: everything, 16×12. Author validation script (or manual check): every mowable tile reachable, at least one full-coverage path exists.

---

## 9. Juice & Feedback Spec (ordered by impact — implement top-down)

1. **Mow pop:** the grass emoji scales to 1.4 and fades over 150ms while 3–5 tiny `✂️`-green CSS particle dots burst outward. One reusable particle function.
2. **Combo audio ladder:** each combo mow plays a synth pluck stepping up a pentatonic scale (C-D-E-G-A, wrapping an octave up), resetting with the combo. This is the single highest-value audio feature.
3. **Mower motion:** CSS `transition: transform <tickMs>ms linear` on the mower element; rotate sprite container 0/90/180/270° to face direction (🚜 flips horizontally via `scaleX(-1)` for left).
4. **Completion moment:** on 100%, 600ms pause, then a slow 1.5s zoom-out/pan across the finished striped lawn, confetti emoji (🎉✨) rain, then score card. This "admire your lawn" beat is a design pillar — do not cut it.
5. **Screen shake:** 2px, 100ms on flower squash only. Never on positive events.
6. **Idle engine:** low soft square-wave hum while moving, −6dB when stopped. Kill entirely when muted/paused.

---

## 10. UI Screens (minimal copy, sentence case)

- **HUD (top bar):** `Level 3 · Flower Bed` | progress `▓▓▓░ 68%` | combo `🔥 ×2.5` (only ≥3) | score. Rush mode adds `⏱ 0:42`.
- **Title:** logo text "Mow Zen 🚜", one button: "Mow". Subtext: "Swipe or arrow keys to steer."
- **Complete card:** stars, score, coins earned, buttons "Next lawn" / "Replay" / "All lawns".
- **Fail card (Rush Hour only):** "Out of gas!" + "Try again" / "All lawns". Zen mode never shows a fail card.
- **Cosmetics (v1.1, stub the data model now):** mower skins `🚜 🦙 🤖 🔥` with coin prices `0/100/250/500`. Llama variant replaces mow-pop particles with 😋. Fire variant tints mowed tiles `🟫`.

Visual style: the lawn is the hero — chrome stays quiet. Background: single warm sky gradient (dawn #FFE8C8 → #BFE3FF), board on a soft-shadowed rounded panel. System font stack, bold weights for numbers only. No decorative UI beyond the confetti moment.

---

## 11. Idle Mode — "The Meadow" 🏡 (retention loop)

One persistent lawn the player owns forever. It regrows in real time — including while the game is closed — and a robo-mower 🤖 tends it automatically, banking coins. The hook: come back to a shaggy meadow, watch it get cleared (or clear a patch yourself), collect.

**Rules (exact):**
- Meadow is a fixed 12×12 grid, unlocked after completing Level 3.
- **Regrowth:** every `regrowMinutes` (starts at 3), one random mowed tile → 🌱. After 24h unattended the meadow is simply 100% overgrown — it never becomes *worse* than full, so returning always feels like opportunity, never punishment. **No decay, no dead plants, no guilt mechanics.**
- **Robo-mower:** mows 1 tile every `roboSeconds` (starts at 20) while the meadow screen is open; earns 1 coin per tile into a **hopper**.
- **Offline progress:** on load, compute `elapsed = now − lastSeen`, simulate regrowth and robo-mowing from that delta (robo works offline at ¼ speed), cap simulation at 12 hours. Hopper caps at `hopperMax` (starts 200) — the cap, not a timer, is what creates the "come back and collect" moment.
- **Collect:** tapping the hopper 🧺 pours coins into the wallet with a coin-shower animation and the pentatonic ladder riff. This is the single most-juiced interaction in the mode.
- **Manual mowing:** the player can drag a finger / hold arrows to drive the robo-mower directly; manually mown tiles pay ×3 coins. Keeps the mode interactive, not just a checklist.
- **Upgrades (coin sinks):** robo speed (5 tiers), hopper size (5 tiers), "lush seeds" (flowers spawn in the meadow; each auto-blooms daily into +25 coins when tapped 🌼), meadow skins (autumn 🍂, snow ❄️ — mowed tiles become sled tracks).
- **Daily bonus:** first visit each calendar day, 3 golden flowers 🌼 are waiting, worth 50 coins each. This plus the hopper cap is the entire comeback mechanic — deliberately no streaks, no FOMO timers. Zen ethos applies to retention too.

**Persistence requirement:** the Meadow depends on `localStorage` (available on the GitHub Pages origin), storing `{lastSeen, meadowGrid, hopper, upgrades}`. If storage throws (private browsing), hide the Meadow button entirely rather than shipping a broken idle mode. Offline catch-up uses the client clock in v1 — acceptable, since coins are single-player currency; server-authoritative time only matters once leaderboards exist (§16).

**Economy note:** meadow coin income should roughly equal 1 completed level per 30 min of idling, so the main levels always remain the faster path — the meadow is dessert, not dinner.

## 12. Architecture Sketch

```
/src (or single file, sections in this order)
  levels.js      — LEVELS array (ASCII maps) + parser + validator
  state.js       — createGame(level) → {grid, mower, score, combo, mode, timers}
  engine.js      — tick(): applyInput → moveMower → resolveTile → moveCaterpillar
                   → checkComplete; pure function of state where possible
  input.js       — key + swipe → inputQueue (length 1)
  render.js      — diff-based DOM updates (only touched cells re-render per tick)
  audio.js       — initOnGesture(), pluck(step), hum(on/off), sad(), fanfare()
  ui.js          — state-machine screens, HUD bindings
  meadow.js      — idle sim: simulate(elapsedMs, state) → newState (pure,
                   deterministic; same function runs live ticks and offline
                   catch-up so the two can never drift apart)
  save.js        — load/save/export; feature-detect storage
```

Keep `engine.tick()` pure/deterministic (pass RNG seed for caterpillar) — this makes the whole game unit-testable and replayable.

---

## 13. Acceptance Criteria & Test Checklist

**Definition of done for v1:**
- [ ] All 10 levels completable with 3 stars by a competent player (author-verified paths exist).
- [ ] First-session playtest: a new player reaches Level 3 with zero verbal instruction.
- [ ] 60fps rendering on a mid-range phone at 16×12 (DOM diffing, no full-grid re-render).
- [ ] No console errors across Chrome, Safari, Firefox; emoji legible on all three OS emoji fonts.
- [ ] Every edge case in §7 manually verified (write a 9-line test script and check them off).
- [ ] Muted playthrough is fully playable; reduced-motion playthrough is fully playable.
- [ ] Refresh mid-level → returns to level select with progress intact (standalone build only).

- [ ] Zen mode contains zero code paths that reach LEVEL_FAILED (assert in tests).
- [ ] Meadow offline sim: closing for 1h / 13h (cap) / clock-set-backwards all produce sane state (never negative, never over cap).
- [ ] Storage unavailable → Meadow button hidden, rest of game unaffected.
- [ ] Deployed to GitHub Pages and verified at the `github.io` URL (relative paths correct under the repo subpath, hard-refresh shows the latest version).
- [ ] Touch verified on a real iPhone (Safari) and Android phone (Chrome): no magnifier/text-selection popups, no pull-to-refresh mid-game, no double-tap zoom, D-pad reachable one-handed, L-shaped corner swipe executes both turns.
- [ ] Full playthrough of levels 1–5 possible using only the D-pad, and separately using only swipes.

**Unit tests worth writing (engine + meadow):** illegal-input discard, combo math at boundaries (4→5 mows, cap ×4), overgrown two-pass, completion lock-in vs. caterpillar same-tick regrow, airlift target selection, `meadow.simulate` determinism and 12h cap, hopper cap.

---

## 14. Build Order (milestones, each independently demoable)

1. **M1 — Moving mower on a grid** (grid render, tick loop, input queue, walls). ~ core risk retired here.
2. **M2 — Mowing + completion** (tile resolution, progress %, complete card). *Game is fun at M2 or the design has a problem — playtest here.*
3. **M3 — Score, combo, audio ladder, mow pop.**
4. **M4 — Full tile set** (flowers, rocks, overgrown, airlift rescue) + levels 1–7.
5. **M5 — Caterpillar, Rush Hour, levels 8–10.**
6. **M6 — The Meadow** (save system first, then `meadow.simulate`, then UI). Ship behind the Level-3 unlock so it can slip without blocking launch.
7. **M7 — Polish pass** (completion pan, stars, coins, edge-case sweep, cross-browser).

## 15. Explicit Non-Goals (v1)

No multiplayer, no level editor UI (ASCII authoring only), no canvas renderer, no external assets, no accounts, no diagonal movement, no multiple caterpillars, no monetization, **no push notifications or streak mechanics** (the Meadow's hopper cap and daily flowers are the only comeback hooks), **no backend** — v1 ships as pure static files. Cosmetics are data-stubbed but the shop UI is v1.1.

## 16. Deployment & Backend Plan

**GitHub Pages (v1 — launch config):**
- Repo layout: `/docs/index.html` (+ js/css files, or one inlined file). Enable Pages → deploy from `main:/docs`. Zero CI needed; a push is a deploy.
- If a build step ever appears, switch to the official `actions/deploy-pages` workflow — but the spec's no-build-step rule means this shouldn't be needed for v1.
- **Cache busting:** Pages/CDN caching is aggressive. Version query-string every script tag (`game.js?v=1.0.3`) and bump on release, or inline everything into `index.html` (recommended — one file, atomic deploys, nothing to bust).
- HTTPS is automatic; required anyway for a future PWA wrapper.
- Add a `404.html` copy of `index.html` so deep links (e.g. `/#level-5` shared URLs) survive.

**AWS Lambda (v1.1 — only when leaderboards/cloud saves ship):**
- Shape: API Gateway (HTTP API) → Lambda (Node) → DynamoDB. Two tables: `scores` (PK: `levelId`, SK: `score#playerId`) and `saves` (PK: `playerId`).
- Endpoints: `POST /scores` (levelId, score, replaySeed), `GET /scores/{levelId}?top=20`, `PUT /save`, `GET /save`.
- **CORS:** allow-origin locked to the exact Pages origin `https://<user>.github.io` — not `*`.
- **Anti-cheat (proportionate, not paranoid):** the engine is deterministic (§12), so a score submission includes the input sequence + RNG seed; the Lambda replays it server-side with the same engine code (shared module) and rejects mismatches. This is the payoff for keeping `tick()` pure. Also: server timestamps replace client clock for Meadow catch-up once cloud saves exist.
- Identity: anonymous `playerId` UUID in localStorage for v1.1; real auth is explicitly deferred.
- Cost guardrail: HTTP API + Lambda + on-demand DynamoDB is ~$0 at hobby scale; set a $5 billing alarm anyway.

**Decision rule for the team:** any proposed feature must answer "does this *require* a server?" If the answer is no — and for everything in v1 it is no — it stays client-side on Pages.

---

*Resolved decisions: Zen mode has **no fail state** (stuck → airlift rescue, §7.1). Retention is handled by the Meadow idle mode (§11). Hosting is GitHub Pages, static-only for v1; AWS Lambda enters only at v1.1 for leaderboards/cloud saves (§16).*
