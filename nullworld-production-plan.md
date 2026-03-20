# Nullworld — Full Production Plan
**Developer:** Ashn Interactive  
**Updated:** March 2026  
**Commitment:** 10–20 hrs/week · Bootstrapped · Solo developer  
**Priority platform:** Android · then Steam · then iOS  

---

## Table of Contents
1. [Stack Reference](#1-stack-reference)
2. [Timeline Overview](#2-timeline-overview)
3. [Phase 0 — Pre-Production](#3-phase-0--pre-production-weeks-14)
4. [Phase 1 — Core Engine](#4-phase-1--core-engine-weeks-512)
5. [Phase 2 — Playable Game](#5-phase-2--playable-game-weeks-1324)
6. [Phase 3 — Economy & Market](#6-phase-3--economy--market-weeks-2534)
7. [Phase 4 — Platform Builds](#7-phase-4--platform-builds-weeks-3542)
8. [Phase 5 — Closed Alpha](#8-phase-5--closed-alpha-weeks-4350)
9. [Phase 6 — Open Beta](#9-phase-6--open-beta-weeks-5160)
10. [Phase 7 — Launch](#10-phase-7--launch-weeks-6168)
11. [Phase 8 — Post-Launch](#11-phase-8--post-launch-months-1722)
12. [Monorepo Structure](#12-monorepo-structure)
13. [Game Engine Architecture](#13-game-engine-architecture)
14. [Database Schema](#14-database-schema)
15. [WebSocket Protocol](#15-websocket-protocol)
16. [API Routes](#16-api-routes)
17. [Compliance & Legal Checklist](#17-compliance--legal-checklist)
18. [Infrastructure & Docker](#18-infrastructure--docker)
19. [AI Coding Workflow](#19-ai-coding-workflow)
20. [Key Decisions Log](#20-key-decisions-log)

---

## 1. Stack Reference

| Layer | Technology | Notes |
|---|---|---|
| Client framework | Flutter 3.x | No game engine editor. Pure Dart. |
| Game rendering | Flame 1.18+ | Code-only. No scene files. |
| UI state | Riverpod 2.x | Flutter widget layer only |
| Navigation | go_router 13.x | |
| HTTP client | Dio 5.x | |
| WebSocket client | web_socket_channel 3.x | |
| Local cache | Isar 3.x | Card definitions, collection offline |
| Mobile IAP | purchases_flutter 6.x | RevenueCat SDK |
| Steam IAP | flame_steamworks | Steamworks API wrapper |
| Card art loading | cached_network_image | From Cloudflare R2 CDN |
| UI animations | flutter_animate 4.x | Menu and screen transitions |
| HTTP API server | Hono 4.x on Node 20 LTS | REST endpoints |
| WebSocket server | uWebSockets.js 20.x | Live match rooms |
| Job queue | BullMQ 5.x | Background jobs |
| Auth | Better Auth | Self-hosted, Discord + Google OAuth |
| Database | PostgreSQL 16 | Primary persistent store |
| ORM | Drizzle | Type-safe schema shared across services |
| Cache / ephemeral | Valkey 7.x | Active match state, queues, sessions |
| Reverse proxy | Caddy 2.x | Automatic TLS |
| Containers | Docker Compose v2 | Homelab and VPS |
| Monorepo | Turborepo + pnpm workspaces | |
| Asset CDN | Cloudflare R2 + Worker | Card art, audio assets |
| IAP validation | RevenueCat webhooks | |
| AI coding tools | Claude Code + Cursor in VS Code | |
| iOS CI signing | GitHub Actions macOS runner | Required — no local Mac |

---

## 2. Timeline Overview

At 10–20 hrs/week, realistic launch is **month 17–18** from start.

```
Weeks  1– 4   Phase 0   Pre-production, tooling, repo, auth baseline
Weeks  5–12   Phase 1   TypeScript game engine — complete rules
Weeks 13–24   Phase 2   Flutter board UI, full 80 cards, AI, tutorial
Weeks 25–34   Phase 3   Economy, market, packs, dust, quests
Weeks 35–42   Phase 4   Android build, Steam build, Steam Deck build
Weeks 43–50   Phase 5   Closed alpha — ~20 trusted testers
Weeks 51–60   Phase 6   Open beta — public limited access
Weeks 61–68   Phase 7   Launch — Android + Steam simultaneously
Month 17–22   Phase 8   Post-launch — Set 2, ranked, iOS
```

**Buffer rule:** Each phase has a built-in 20% time buffer. Do not compress it. Solo bootstrapped development consistently takes longer than estimated. The buffer is not slack — it is part of the plan.

---

## 3. Phase 0 — Pre-Production (Weeks 1–4)

**Goal:** Everything set up before a single line of game logic is written. A solid foundation here saves weeks of refactoring later.

### Week 1 — Repository & Tooling

- [ ] Create GitHub repository: `ashn-interactive/nullworld`
- [ ] Initialise Turborepo with `npx create-turbo@latest`
- [ ] Configure pnpm workspaces (`pnpm-workspace.yaml`)
- [ ] Create complete folder structure (see Section 12)
- [ ] Configure `turbo.json`: pipelines for `build`, `test`, `lint`, `dev`
- [ ] Set up `.gitignore` for Flutter, Node, secrets, build outputs
- [ ] VS Code workspace file with recommended extensions:
  - Dart, Flutter, ESLint, Prettier, Drizzle ORM, GitLens, Error Lens
- [ ] Install Claude Code: `npm install -g @anthropic-ai/claude-code`
- [ ] Create `CLAUDE.md` at repo root (see Section 19)
- [ ] GitHub Actions: lint on PR, tests on push to main
- [ ] `.env.example` file with all required environment variable names (no values)

### Week 2 — Flutter App Shell

- [ ] `flutter create apps/client --platforms android,windows,linux`
  - iOS platform added later when CI signing is configured
- [ ] Add all `pubspec.yaml` dependencies (full list in Section 12)
- [ ] Set up go_router with placeholder screens:
  - `/` — Home / main menu
  - `/tutorial` — Tutorial flow
  - `/starter` — Starter deck selection
  - `/game` — Game board (empty Flame canvas)
  - `/collection` — Card collection
  - `/deck-builder` — Deck builder
  - `/shop` — Shop
  - `/market` — Player market
  - `/profile` — Player profile
  - `/settings` — Settings
- [ ] Landscape-only orientation locked in `AndroidManifest.xml` and Flutter app config
- [ ] Dark base theme applied globally — faction accent colours as theme extensions
- [ ] `flutter run` verified on Windows (desktop) and Android physical device

### Week 3 — Backend Shell

- [ ] Scaffold `services/api-server` — Hono, basic middleware, health endpoint
- [ ] Scaffold `services/game-server` — uWebSockets.js, accepts connections, echo test
- [ ] Scaffold `services/worker` — BullMQ, one test job queue, worker process
- [ ] Scaffold `packages/game-engine` — empty TypeScript package, strict mode configured
- [ ] Scaffold `packages/db` — Drizzle configured, connection to local Postgres
- [ ] Scaffold `packages/types` — shared TypeScript types, empty
- [ ] Docker Compose: `postgres` + `valkey` running and healthy locally
- [ ] `GET /health` returns 200 on api-server
- [ ] WebSocket server accepts a connection and echoes a test message
- [ ] `pnpm turbo build` completes without errors across all packages

### Week 4 — Auth & Infrastructure Foundation

- [ ] Better Auth installed and configured in api-server
- [ ] Discord OAuth app created at developer.discord.com
- [ ] Google OAuth app created at console.cloud.google.com
- [ ] Initial Drizzle migration: `users` table
- [ ] `POST /auth/register` — email + password registration
- [ ] `POST /auth/login` — returns JWT
- [ ] `GET /auth/me` — returns current user from JWT
- [ ] Flutter auth flow: register → login → JWT stored in `flutter_secure_storage`
- [ ] JWT attached as `Authorization: Bearer` header on all subsequent API requests
- [ ] Cloudflare R2 bucket created: `nullworld-cards`
- [ ] Cloudflare R2 bucket created: `nullworld-assets`
- [ ] Test: upload a PNG → R2 → retrieve via CDN URL → display in Flutter with `cached_network_image`

**Phase 0 exit criteria:**
- Flutter app runs on Windows and Android, navigation works
- All backend services start without errors via `docker compose up`
- Register → login → authenticated API call works end-to-end
- R2 asset upload and CDN retrieval confirmed working

---

## 4. Phase 1 — Core Engine (Weeks 5–12)

**Goal:** The TypeScript game engine handles a complete game of Nullworld correctly, including all Nullworld-specific rules. No UI. Pure logic, fully tested.

### Week 5–6 — Game State Model

- [ ] `packages/game-engine/src/state/GameState.ts`
- [ ] `Player.ts` — life, mana (current/max), hand, deck, unitZone, buildingZone, graveyard
- [ ] `Card.ts` — all card properties: id, definitionId, controller, HP, currentHP, ATK, keywords, attachments, status
- [ ] `Zone.ts` — typed zone enums: UnitZone, BuildingZone, Hand, Deck, Graveyard, Stack
- [ ] `PriorityStack.ts` — stack entries, push, pass, resolve
- [ ] `Phase.ts` — enum of all phases: Upkeep, Draw, Main1, DeclareAttackers, DeclareBlockers, DamageResolution, Main2, EndStep
- [ ] All state is **immutable** — every function returns a new state, never mutates
- [ ] 100% TypeScript strict mode, zero `any` types
- [ ] Unit tests (Jest) for all state types — construction, serialisation, equality

```typescript
// Core state shape
interface GameState {
  id: string;
  turn: number;
  activePlayer: PlayerId;
  phase: Phase;
  priorityHolder: PlayerId;
  passCount: number;            // resets on any action; at 2 → resolve stack top
  players: Record<PlayerId, PlayerState>;
  stack: StackEntry[];
  seq: number;                  // incremented on every state change for reconciliation
}

interface PlayerState {
  id: PlayerId;
  life: number;                 // starts at 30
  mana: { current: number; max: number };
  hand: CardInstance[];
  deck: CardInstance[];         // index 0 = top of deck
  unitZone: CardInstance[];
  buildingZone: CardInstance[];
  graveyard: CardInstance[];
}
```

### Week 7–8 — Phase Manager & Turn Structure

- [ ] `PhaseManager.ts` — advances through all phases in correct order
- [ ] **Upkeep:** Spawn triggers queued and resolved, "beginning of turn" effects resolve
- [ ] **Draw:** active player draws 1 card (no draw if hand already at 8)
- [ ] **Main Phase 1:** auto-mana refreshes (turn number, max 10), cards playable, abilities activatable
- [ ] **Attack step sub-phases:** DeclareAttackers → DeclareBlockers → DamageResolution
- [ ] **Main Phase 2:** same as Main 1
- [ ] **End step:** discard to 8 if over, turn passes, summoning sickness cleared from surviving units
- [ ] Summoning sickness: units that entered play this turn flagged as `summoningSick: true`, cleared at end step
- [ ] Mulligan: implemented as pre-game phase, both players offered one free full redraw simultaneously
- [ ] Priority system: both players pass consecutively → stack top resolves OR phase advances
- [ ] Unit tests covering full turn sequence from draw to end step

### Week 9–10 — Combat System

- [ ] Declare attackers: validate unit is in UnitZone, not summoning sick (unless Haste), not tapped
- [ ] Declare blockers: validate building is in BuildingZone, one building per attacker only
- [ ] Damage resolution — simultaneous:
  - Blocked unit → building: unit.ATK reduces building.currentHP
  - Blocking building → unit: building.ATK (if > 0) reduces unit.currentHP
  - Unblocked unit → opponent life: unit.ATK reduces opponent.life
- [ ] Trample overflow: if unit.ATK > blocking building.currentHP, excess goes to life total
- [ ] State-based effects after every damage resolution:
  - Any card at currentHP ≤ 0 → moved to graveyard
  - All attached Relics and Programs moved to graveyard simultaneously with host
- [ ] Unit tests: blocked combat, unblocked combat, trample, simultaneous destruction

### Week 11 — Keyword Registry

- [ ] `KeywordRegistry.ts` — plugin map, `register()` function, `getHandler()` function
- [ ] `KeywordHandler` interface with all hooks (see GDD Section 8)
- [ ] All 11 launch keywords implemented as individual files:
  - `flying.ts` — canBeBlocked returns false unless blocker has Reach
  - `reach.ts` — canBlock returns true for Flying attackers
  - `trample.ts` — onDamageCalculation: overflow to life total
  - `stealth.ts` — canBeBlocked always returns false
  - `haste.ts` — onDeclareAttacker: ignore summoning sickness check
  - `vigilance.ts` — building does not tap on ability activation
  - `fortified.ts` — onEnterBattlefield: +2 HP applied to card
  - `siege.ts` — onDealDamageToBuilding: +1 damage to life total
  - `spawn.ts` — onBeginUpkeep: place named card onto battlefield
  - `ward.ts` — onDamageCalculation: first N damage per turn prevented
  - `phantom.ts` — onDamageCalculation: building damage to this unit = 0
- [ ] Unit tests for every keyword interaction, including edge cases (Stealth + Trample, Flying vs no Reach)

### Week 12 — Card Definitions & AI Opponent

- [ ] `CardDefinition.ts` — complete schema (see Section 13)
- [ ] `EffectRegistry.ts` — map from card ID to effect function(s)
- [ ] 20 placeholder cards defined with full effects — enough for a complete playable game
- [ ] `RuleBasedBot.ts` — AI opponent, standard difficulty:
  - `getLegalActions()` — enumerate all valid actions for given state and player
  - Prioritise lethal attack combinations first
  - Play highest-value card affordable this turn
  - Assign buildings to block efficiently (protect most valuable buildings)
  - Pass priority when no beneficial action available
- [ ] `BoardEvaluator.ts` — score board state for AI decision-making:
  - Unit power sum, building HP sum, life delta, hand size, mana efficiency
- [ ] Full AI vs AI game runnable as a deterministic unit test with a fixed seed
- [ ] Game resolves completely without infinite loops or illegal state transitions

**Phase 1 exit criteria:**
- AI vs AI game completes successfully in a unit test
- All 11 keywords behave correctly with no edge case failures
- Phase sequence never gets stuck
- Priority stack resolves correctly with interleaved instant effects
- Zero TypeScript strict mode errors across entire game-engine package
- Test coverage ≥ 80% on game-engine package

---

## 5. Phase 2 — Playable Game (Weeks 13–24)

**Goal:** A human can play a full game of Nullworld against the AI on their Android phone. All 80 launch cards exist and work correctly.

### Week 13–14 — WebSocket Match Server

- [ ] `services/game-server` — uWebSockets.js HTTP + WebSocket server
- [ ] `MatchRoom.ts` — one instance per active match:
  - Stores authoritative `GameState`
  - Receives player actions via WebSocket
  - Validates action against game-engine
  - On valid action: updates state, broadcasts to both players
  - On invalid action: sends `action_rejected` to sender only
- [ ] `MessageRouter.ts` — routes incoming message types to handlers
- [ ] Match state stored in Valkey: key `match:{matchId}:state`
- [ ] Reconnect: client sends `reconnect` with matchId + auth token → receives current state
- [ ] Match end: winner determined → state flushed to Postgres `matches` table → Valkey key deleted
- [ ] `services/api-server` — `POST /match/vs-ai` creates a match room, returns matchId + WebSocket URL
- [ ] Disconnect handling: **[UNDECIDED — resolve before this milestone]** grace period before win awarded

### Week 15–16 — Flutter Game Board (Structural)

- [ ] `apps/client/lib/game/nullworld_game.dart` — extends `FlameGame`
- [ ] `CardComponent` — base card rendering:
  - Card frame, placeholder art (grey rectangle), name text, ATK/HP text, cost text
  - Tap to preview full size
  - Visual state: normal, tapped, selected, damaged, destroyed
- [ ] `UnitZoneComponent` — renders unit cards in a horizontal row
- [ ] `BuildingZoneComponent` — renders building cards in a horizontal row
- [ ] `HandComponent` — renders hand cards slightly overlapping building zone, scrollable if > 5 cards
- [ ] Board layout matches GDD Section 15 exactly — landscape only
- [ ] `WsClient.dart` — connects to game-server WebSocket, sends/receives typed messages
- [ ] `GameStateProvider` (Riverpod) — holds current game state, board re-renders on update
- [ ] Playing a card: drag from hand to correct zone → sends `play_card` action to server
- [ ] End Turn button → sends `end_turn` action

### Week 17–18 — Combat UI

- [ ] **Declare attackers:** during attack step, player's units are tap-selectable; tapping toggles selection; "Confirm Attackers" button sends `declare_attackers` action
- [ ] **Declare blockers:** opponent's attacking units shown with arrows; player drags their buildings onto attacking unit arrows to assign blockers; "Confirm Blockers" button sends `declare_blockers` action
- [ ] Attack arrows rendered as lines from attacking unit to target/life total
- [ ] Damage animation: brief shake + red flash on damaged cards
- [ ] Destruction animation: card slides off screen to graveyard position
- [ ] Life total updates with brief count-down animation
- [ ] Summoning sickness indicator: newly played units shown with a visual indicator until next turn
- [ ] AI opponent actions visualised: AI's cards animate as if controlled by a player

### Week 19–20 — Priority & Stack UI

- [ ] Stack zone: vertical list in centre of board, most recent entry on top
- [ ] Each stack entry shows: card name, controller indicator, target(s)
- [ ] "Pass Priority" button always visible and accessible during priority windows
- [ ] "Your Priority" / "Opponent's Priority" indicator clearly visible
- [ ] Priority auto-pass when timer expires — **[timer duration UNDECIDED — resolve before this week]**
- [ ] Instant Programs in hand are highlighted as playable during priority windows
- [ ] Non-instant cards are greyed out during opponent's priority
- [ ] Stack resolution: entries animate off stack one by one with effect visuals

### Week 21–22 — All 80 Cards

- [ ] All 5 factions × 16 cards = 80 faction cards defined in EffectRegistry
- [ ] 15 neutral cards defined
- [ ] Total: ~80 cards, all with complete and correct effects
- [ ] Placeholder art for all 80 cards loaded from R2 CDN
- [ ] All card text renders correctly at both phone and desktop sizes
- [ ] Every card playable in a complete game without errors or unhandled exceptions
- [ ] Regression test: play every card type in an AI vs AI game, verify no crashes

### Week 23 — Tutorial System

- [ ] Tutorial state machine: scripted AI opponent actions, guided player prompts
- [ ] Board locked — player cannot perform actions outside the guided step
- [ ] Prompts rendered as overlay text pointing at relevant board element
- [ ] Tutorial Match 1: mana system, playing a unit, attacking, unblocked damage
- [ ] Tutorial Match 2: playing a building, blocking, combat damage, building death
- [ ] Tutorial Match 3: playing a Program, a Relic, priority window, passing priority
- [ ] Skip tutorial button available after match 1
- [ ] Tutorial completion → starter deck selection screen

### Week 24 — Starter Deck Selection & Profile

- [ ] Starter deck selection screen: 3 decks shown with faction art, playstyle description, stat summary (aggro/control/midrange indicator)
- [ ] Player selects one → deck granted → stored in `decks` table as player's starting deck
- [ ] Unlock tracking: match count stored in user profile
- [ ] After 5 matches: second deck selection unlocked, notification shown on home screen
- [ ] After 15 matches: third deck unlocked
- [ ] Basic profile screen: username, avatar (default), wins, losses, total matches
- [ ] Settings screen: audio on/off, logout

**Phase 2 exit criteria:**
- Human vs AI full game playable on Android phone and Windows
- All 80 cards implemented and functional — no unhandled effects
- Tutorial completable from fresh install
- Starter deck selection and unlock progression working
- No crash bugs, no game state corruption

---

## 6. Phase 3 — Economy & Market (Weeks 25–34)

**Goal:** Complete economy loop from earning Shards to opening packs to crafting cards. Market working. Compliance restrictions applied.

### Week 25–26 — Currency & Ledger

- [ ] Full economy Drizzle schema migrated (see Section 14)
- [ ] Double-entry ledger enforced — all currency flows write two rows minimum
- [ ] User balance always computed as `SUM(amount) WHERE userId = x AND currency = y` — never stored as a field
- [ ] `GET /economy/balance` — returns Shards, Void Crystals, Dust balances
- [ ] Match completion → BullMQ job → 15 Shards (win) or 5 Shards (loss) credited via ledger
- [ ] Daily quest system:
  - 3 quests generated per account per day, reset at midnight UTC
  - Quest progress tracked via match event log in Postgres
  - Quest completion → BullMQ job → Shard reward via ledger
  - Quest examples: "Win 2 matches", "Play 5 Buildings", "Deal 20 damage with units"
- [ ] Quest display in profile / home screen

### Week 27–28 — Pack System

- [ ] `services/worker/src/jobs/pack_open.ts` — gacha logic:
  - Slot 1–3: Common
  - Slot 4: Uncommon
  - Slot 5: Rare (80%) or Mythic (20%)
  - Any slot: 5% independent chance of being Alt Art version
  - Guaranteed rare-or-better every pack (slot 5 is minimum Rare)
- [ ] Pity counter: stored in Valkey per user, key `pity:{userId}:mythic`
  - Increments each pack opened without a Mythic
  - At 10: Mythic guaranteed, counter resets
  - Counter survives server restarts (Valkey persistence enabled)
- [ ] `POST /shop/buy-pack` — deduct Shards via ledger → enqueue `pack_open` job → return card instance IDs
- [ ] All pull rates stored in a single config object — one place to update, propagates everywhere
- [ ] Pull rates displayed in UI before every pack purchase (required by Apple, Google, all major regulators)
- [ ] Flutter pack opening animation:
  - Pack slides in, glows, cracks open
  - Cards revealed one by one with rarity colour flash
  - Alt Art and Mythic get enhanced reveal treatment
  - "Open Another" / "Done" buttons after all 5 cards shown

### Week 29 — Dust System

- [ ] Disenchant: select cards in collection → preview dust value → confirm → cards removed from collection, dust credited via ledger
- [ ] Safety check: cannot disenchant the last copy of a card currently in an active deck
- [ ] Craft interface: browse full card pool (owned and not owned), show dust cost, "Craft" button
- [ ] Craft: deduct dust via ledger → create new card instance → add to collection
- [ ] Alt Art: disenchantable for 400 dust, not craftable
- [ ] Craft and disenchant history accessible in profile

### Week 30–31 — Collection & Deck Builder

- [ ] Collection screen: card grid, sorted by faction then rarity by default
- [ ] Filters: faction, card type (Unit/Building/Program/Relic), rarity, owned/all
- [ ] Search: by card name (client-side filter on cached collection)
- [ ] Card detail view: full card art, all stats, effect text, flavour text, owned copy count, dust value
- [ ] Deck builder:
  - Browse owned cards + greyed-out unowned cards
  - Add/remove cards with quantity counter (max 3, max 1 Legendary)
  - Live deck validation: minimum 40 cards, copy limits, Legendary limit
  - Format legality check: Standard or Eternal selector
  - Deck faction identity badge auto-calculated (mono, dual, multi)
  - Save deck → `decks` table, name required
  - Maximum 20 saved decks per account
- [ ] Deck code export: generates shareable string
- [ ] Deck code import: paste string → populates deck builder (unowned cards flagged)

### Week 32–33 — Player-to-Player Market

- [ ] Market listing: select card from collection → enter Shard price → confirm
  - Card moves to `escrow` status in `card_instances` — removed from collection view, locked from deck use
  - Listing row created in `market_listings`
- [ ] Market browse: paginated card listing, filters by faction/type/rarity, sort by price
- [ ] Buy listing — atomic Postgres transaction (all-or-nothing):
  1. Lock listing row for update
  2. Verify buyer Shard balance ≥ price
  3. Ledger entry: debit buyer full price
  4. Ledger entry: credit seller (price × 0.95, rounded down)
  5. Ledger entry: credit platform account 5% commission
  6. Transfer `card_instances.owner_id` to buyer
  7. Set `card_instances.status` → `owned`
  8. Set `market_listings.status` → `sold`, record buyer and timestamp
- [ ] Cancel listing: card returns to `owned` status, listing marked `cancelled`
- [ ] In-app notification when a listing sells
- [ ] Geo-restriction: market UI hidden entirely for accounts registered in Belgium, Netherlands, China

### Week 34 — Shop Screen & Compliance

- [ ] Shop screen: packs displayed with Shard cost, Void Crystal cost (if applicable)
- [ ] Each pack listing shows: card count, guaranteed rarity breakdown, exact pull odds
- [ ] Odds display is mandatory — cannot be hidden or dismissed
- [ ] Belgium / Netherlands accounts: Void Crystals purchase button absent entirely, tooltip explains local regulations
- [ ] China accounts: market link absent, odds display extra prominent per local requirements
- [ ] Region applied at account creation → stored in user record → enforced server-side, not just client-side
- [ ] Void Crystal IAP products listed in shop UI — actual payment integration comes in Phase 4
- [ ] Purchase history screen: all transactions, pack openings, market buys/sells

**Phase 3 exit criteria:**
- Full loop working: play matches → earn Shards → buy packs → open packs → dust extras → craft wanted cards
- Market buy/sell with commission working, tested with two accounts
- Compliance geo-restrictions enforced server-side
- Pull rates displayed accurately on every pack
- All ledger operations atomic — no partial state possible

---

## 7. Phase 4 — Platform Builds (Weeks 35–42)

**Goal:** Production builds exist for Android and Steam. Signed, packaged, and successfully installed on clean devices.

### Week 35–36 — Android Build & Play Store

- [ ] `android/app/build.gradle` — package name: `com.ashninteractive.nullworld`
- [ ] App icon: all densities (mdpi through xxxhdpi) + adaptive icon
- [ ] Splash screen configured
- [ ] Minimum SDK: Android 6.0 (API 23)
- [ ] `flutter build appbundle --release` — produces `.aab`
- [ ] Sign with upload keystore — **store keystore file securely, never commit to git**
- [ ] `keystore.jks` backed up to a second secure location immediately
- [ ] Test signed APK on 3 different Android devices (different manufacturers if possible)
- [ ] Google Play Console account created (€25 one-time)
- [ ] App listing created — internal testing track
- [ ] Upload AAB to internal testing, install via Play Store on test device
- [ ] Google Play Billing v6 integration via `in_app_purchase` plugin:
  - Products configured in Play Console
  - Test purchase flow verified with test account (no real charges)
- [ ] Content rating: IARC questionnaire completed — select violence, drug references
- [ ] Privacy policy URL required by Play Store — publish a basic one (see Section 17)

### Week 37–38 — Steam Build & Steamworks

- [ ] `flutter build windows --release`
- [ ] Test on a clean Windows 10/11 VM with no Flutter or VS installed — verify all required DLLs present
- [ ] Package with Inno Setup → `NullworldInstaller.exe`
- [ ] Steam developer account created ($100 one-time fee)
- [ ] Steamworks app created — note App ID
- [ ] `flame_steamworks` integrated:
  - Steam overlay
  - Steam achievements (define 15 launch achievements — see below)
  - Steam cloud saves (sync deck data)
  - Steam IAP (micro-transactions via Steam wallet)
- [ ] `steam_appid.txt` placed in build output directory
- [ ] Test Steam build on developer account — overlay appears, achievements fire
- [ ] Steam store page: description, screenshots (minimum 5), system requirements
- [ ] Steam age rating tool completed

**Launch Achievements (15):**
1. First Blood — Win your first match
2. Builder — Have 3 buildings in play simultaneously
3. Swarm — Have 5 units in play simultaneously
4. Architect — Play your 50th building
5. Commander — Play your 100th unit
6. Untouchable — Win a match without taking any damage
7. Shadow War — Win a match using only Stealth units for damage
8. Fortress — Block 10 attacks with buildings in one match
9. The Grind — Play 50 total matches
10. Collector — Own 40 different cards
11. Theorist — Save 5 different decks
12. Market Day — Complete your first market trade
13. Opener — Open 10 packs
14. Craftsman — Craft your first card
15. True Believer — Complete the tutorial

### Week 39 — Steam Deck (Linux) Build

- [ ] `flutter build linux --release`
- [ ] Test on Steam Deck hardware or Linux VM matching SteamOS specs
- [ ] Verify all UI elements accessible with touch input (finger-sized tap targets, minimum 44×44pt)
- [ ] Verify landscape orientation on Steam Deck display (1280×800)
- [ ] Upload Linux build alongside Windows build in Steamworks
- [ ] Request Steam Deck Verified or Playable rating from Valve

### Week 40 — iOS CI Setup (Future Platform Preparation)

- [ ] GitHub Actions macOS runner configured for iOS builds
- [ ] Apple Developer account created ($99/year — required)
- [ ] Bundle ID registered: `com.ashninteractive.nullworld`
- [ ] Fastlane configured for automated iOS signing and build
- [ ] `flutter build ipa` running successfully in CI
- [ ] TestFlight internal build uploaded — verify install on iPhone
- [ ] **Note:** iOS not launching until Phase 8. This week is setup only so the pipeline exists.

### Week 41–42 — RevenueCat IAP Integration (Live)

- [ ] RevenueCat account created, app configured for Android and iOS
- [ ] IAP products created in Play Console and App Store Connect matching RevenueCat product IDs:
  - `starter_bundle` (one-time, first purchase only)
  - `crystals_small`, `crystals_medium`, `crystals_large`
  - Individual cosmetic products
- [ ] `purchases_flutter` SDK initialised on app start
- [ ] Purchase flow: user taps buy → native purchase sheet → RevenueCat validates → webhook fires
- [ ] `POST /iap/webhook` — RevenueCat webhook receiver on api-server:
  - Verify RevenueCat signature header
  - Extract event type and user ID
  - Enqueue `iap_grant` BullMQ job
- [ ] `services/worker/src/jobs/iap_grant.ts`:
  - Check `iap_receipts` for `transaction_id` — reject duplicate (idempotency)
  - Grant appropriate Void Crystals or items via ledger
  - Mark receipt as `granted`
- [ ] Test end-to-end: real purchase on Android → webhook → crystals appear in app
- [ ] Refund handling: RevenueCat sends `CANCELLATION` event → worker revokes grant → ledger debit

**Phase 4 exit criteria:**
- Android build installable from Play Store internal track
- Steam build installable from Steam developer account
- Steam Deck build tested and functional
- Real IAP purchase works end-to-end on Android with Void Crystals granted
- iOS CI pipeline builds successfully (even though iOS not launched yet)

---

## 8. Phase 5 — Closed Alpha (Weeks 43–50)

**Goal:** Find and fix everything a small group of real testers will break.

### Week 43 — Alpha Preparation

- [ ] Set up production server environment (VPS or homelab external access)
- [ ] Docker Compose production configuration (see Section 18)
- [ ] Caddy configured with real domain (e.g. `nullworld.gg` or similar)
- [ ] SSL working, all services reachable
- [ ] Production Postgres backups automated: daily pg_dump to R2
- [ ] Monitoring: basic uptime check on all services (UptimeRobot or similar, free tier)
- [ ] Error logging: integrate Sentry free tier into Flutter app and Node services
- [ ] Alpha build distributed via Play Store internal testing track
- [ ] Alpha build distributed via Steam developer access (steamdb test key)
- [ ] Invite ~20 testers — people who understand TCGs and will give detailed feedback

### Weeks 44–49 — Alpha Iteration

Each week during alpha follows this cycle:

- [ ] Collect feedback via a simple form (Google Forms) after each play session
- [ ] Triage reported bugs: crash → fix immediately; wrong rules → fix this week; UX issues → backlog
- [ ] Priority fix order: crashes → desync bugs → rules errors → UX → visual polish
- [ ] Weekly build pushed to testers
- [ ] Track: average match length, most-played cards, most common disconnect point, UI confusion moments

**Specific alpha targets:**
- [ ] Verify priority stack never desyncs between two real human players
- [ ] Verify all 80 cards function correctly in real matches (not just AI tests)
- [ ] Verify pack opening grants correct cards and pity counter works
- [ ] Verify market listing, buying, and escrow all work correctly
- [ ] Verify compliance geo-blocking works for test accounts in restricted regions
- [ ] Verify Shard earning from match wins and quest completion
- [ ] Identify any balance issues — cards that end games too quickly or are never played

### Week 50 — Alpha Exit

- [ ] All P0 (crash) and P1 (rules correctness) bugs resolved
- [ ] Match desync rate < 1% over 200 test matches
- [ ] Average match length measured and acceptable (target: 15–25 minutes)
- [ ] Store listings reviewed and ready for public: screenshots, description, trailer (even a simple screen capture)
- [ ] Privacy policy finalised and hosted
- [ ] Terms of service finalised and hosted

**Phase 5 exit criteria:**
- Zero known crash bugs
- No game state desync in last 50 test matches
- All 80 cards confirmed working by testers
- Production infrastructure stable under alpha load

---

## 9. Phase 6 — Open Beta (Weeks 51–60)

**Goal:** Public access. Real players. Find scale issues and balance problems before launch.

### Week 51 — Beta Launch

- [ ] Android: move from internal testing to open testing track on Play Console
- [ ] Steam: enable Steam Playtest (free, separate from main game)
- [ ] Announce beta on social channels — keep expectations low, "work in progress" framing
- [ ] In-game beta feedback button (opens a form or sends a report)
- [ ] Beta disclaimer shown on first launch: "Data may be wiped before full launch"

### Weeks 52–59 — Beta Iteration

- [ ] Monitor server load — scale VPS if needed
- [ ] Monitor Postgres query performance — add indexes where slow
- [ ] Monitor Valkey memory usage — active match states are small but accumulate
- [ ] Weekly balance review: identify dominant cards and strategies
- [ ] Balance patches via card data updates (no client update needed for stat changes)
  - Card stats and effect parameters are in the database — server reads them at match start
  - Only code-level effect changes require a build update
- [ ] Track matchmaking quality — wait times, match quality (win rates approaching 50/50 for balanced decks)
- [ ] Implement any critical UX improvements from beta feedback

### Week 60 — Beta Exit

- [ ] All services stable under beta player load
- [ ] No critical balance issues remaining
- [ ] Store listings final: trailer, screenshots, full description
- [ ] Launch pricing confirmed for all IAP products
- [ ] All legal requirements met (see Section 17)
- [ ] Press / content creator outreach (optional, bootstrapped — focus on TCG Discord communities)
- [ ] Launch date set and communicated to testers

**Phase 6 exit criteria:**
- Servers stable under real player load
- No game-breaking balance issues
- Store submissions ready for Android and Steam
- Launch date confirmed

---

## 10. Phase 7 — Launch (Weeks 61–68)

**Goal:** Public launch on Android and Steam simultaneously.

### Week 61–62 — Submission

- [ ] Android: submit to Google Play production track — review typically 1–7 days
- [ ] Steam: submit for review — typically 3–5 days
- [ ] Prepare launch announcement post (TCG communities, Reddit r/deckbuildinggames, social)
- [ ] Verify all IAP products are live and purchasable in production

### Week 63 — Launch Day

- [ ] Launch Android and Steam simultaneously
- [ ] Monitor server load in real-time — have VPS scaling plan ready
- [ ] Monitor Sentry for error spikes
- [ ] Monitor Play Store and Steam reviews for recurring critical feedback
- [ ] Be available to push a hotfix build within 24 hours if needed
- [ ] Communicate with players: Discord server (or similar) for announcements

### Weeks 64–68 — Post-Launch Stabilisation

- [ ] Fix all P0/P1 bugs within 48 hours of discovery
- [ ] Weekly patch cadence: balance tweaks, UX improvements, bug fixes
- [ ] Collect data: most-played cards, win rates by faction, average match length, IAP conversion rate
- [ ] Review economy health: Shard earn rates vs pack costs vs engagement
- [ ] Begin Set 2 design based on data from live game

**Phase 7 exit criteria:**
- Game live on Google Play and Steam
- No P0 bugs in live build
- Server stable under launch load
- Player retention data being collected

---

## 11. Phase 8 — Post-Launch (Months 17–22)

### Month 17–18 — Set 2 Development
- [ ] 60 new cards designed, balanced, and implemented
- [ ] 2 new keywords added to KeywordRegistry — no engine changes required
- [ ] New card art (AI placeholder or first commissioned pieces)
- [ ] New building subtype: Fortress (immune to unit damage, only removable by Programs)
- [ ] Standard format becomes meaningful (2 sets now exist)

### Month 18–19 — Ranked Mode
- [ ] ELO rating system (starting ELO: 1000, K-factor: 32 standard, 64 for placements)
- [ ] Ranked queue separate from casual queue
- [ ] Seasonal rank badges (reset each season, 3 months)
- [ ] Season end rewards: Shards and exclusive cosmetic based on rank achieved
- [ ] Ranked match history in profile

### Month 19–20 — iOS Launch
- [ ] iOS build pipeline already exists from Phase 4 Week 40
- [ ] App Store review submission — allow 1–2 weeks review time
- [ ] App Store IAP products live
- [ ] TestFlight public beta before App Store launch (optional)
- [ ] Coordinate iOS launch to coincide with a content update for visibility

### Month 20–22 — Set 2 Launch
- [ ] Set 2 "Fractured Realms" — 60 cards released
- [ ] Pack opening for new set available immediately
- [ ] Draft / limited format design begins (target: Set 3)
- [ ] Replay system design and implementation begins

---

## 12. Monorepo Structure

```
nullworld/
├── turbo.json
├── pnpm-workspace.yaml
├── package.json
├── CLAUDE.md                         ← AI coding context (see Section 19)
├── .env.example
│
├── apps/
│   └── client/                       ← Flutter app
│       ├── lib/
│       │   ├── main.dart
│       │   ├── game/                 ← Flame game layer (match board only)
│       │   │   ├── nullworld_game.dart
│       │   │   ├── components/
│       │   │   │   ├── card_component.dart
│       │   │   │   ├── unit_zone_component.dart
│       │   │   │   ├── building_zone_component.dart
│       │   │   │   ├── hand_component.dart
│       │   │   │   └── stack_indicator_component.dart
│       │   │   ├── animations/
│       │   │   │   ├── card_attack_animation.dart
│       │   │   │   ├── card_destroy_animation.dart
│       │   │   │   ├── damage_flash_animation.dart
│       │   │   │   └── pack_open_animation.dart
│       │   │   └── input/
│       │   │       ├── drag_handler.dart
│       │   │       └── attacker_selector.dart
│       │   ├── ui/                   ← Flutter widget layer (all screens)
│       │   │   ├── screens/
│       │   │   │   ├── home_screen.dart
│       │   │   │   ├── tutorial_screen.dart
│       │   │   │   ├── starter_selection_screen.dart
│       │   │   │   ├── game_screen.dart
│       │   │   │   ├── collection_screen.dart
│       │   │   │   ├── deck_builder_screen.dart
│       │   │   │   ├── shop_screen.dart
│       │   │   │   ├── market_screen.dart
│       │   │   │   ├── profile_screen.dart
│       │   │   │   └── settings_screen.dart
│       │   │   ├── widgets/
│       │   │   │   ├── card_preview_widget.dart
│       │   │   │   ├── pack_display_widget.dart
│       │   │   │   ├── deck_list_widget.dart
│       │   │   │   └── life_mana_display.dart
│       │   │   └── theme/
│       │   │       ├── app_theme.dart
│       │   │       └── faction_colours.dart
│       │   ├── network/
│       │   │   ├── ws_client.dart
│       │   │   ├── api_client.dart
│       │   │   └── reconciler.dart   ← client prediction + server reconciliation
│       │   ├── engine_mirror/        ← Dart mirror of TypeScript rules (prediction only)
│       │   │   ├── game_state.dart
│       │   │   ├── action.dart
│       │   │   ├── priority_stack.dart
│       │   │   ├── keyword_registry.dart
│       │   │   └── state_based_effects.dart
│       │   ├── iap/
│       │   │   ├── revenuecat_service.dart
│       │   │   └── steam_iap_service.dart
│       │   └── providers/            ← Riverpod providers
│       │       ├── auth_provider.dart
│       │       ├── game_state_provider.dart
│       │       ├── collection_provider.dart
│       │       └── economy_provider.dart
│       ├── pubspec.yaml
│       └── test/
│
├── services/
│   ├── api-server/                   ← Hono HTTP — all REST endpoints
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── routes/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── match.ts
│   │   │   │   ├── cards.ts
│   │   │   │   ├── decks.ts
│   │   │   │   ├── collection.ts
│   │   │   │   ├── shop.ts
│   │   │   │   ├── market.ts
│   │   │   │   ├── economy.ts
│   │   │   │   ├── quests.ts
│   │   │   │   └── iap.ts
│   │   │   └── middleware/
│   │   │       ├── auth.ts
│   │   │       ├── rate_limit.ts
│   │   │       └── region.ts         ← compliance region check
│   │   └── package.json
│   │
│   ├── game-server/                  ← uWebSockets.js — live match rooms
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── match_room.ts
│   │   │   ├── message_router.ts
│   │   │   ├── reconnect_handler.ts
│   │   │   └── ai/
│   │   │       └── bot_player.ts
│   │   └── package.json
│   │
│   └── worker/                       ← BullMQ background jobs
│       ├── src/
│       │   ├── index.ts
│       │   └── jobs/
│       │       ├── iap_grant.ts
│       │       ├── pack_open.ts
│       │       ├── match_archive.ts
│       │       ├── quest_progress.ts
│       │       └── market_settle.ts
│       └── package.json
│
└── packages/
    ├── game-engine/                  ← TypeScript game rules (server-authoritative)
    │   ├── src/
    │   │   ├── index.ts
    │   │   ├── state/
    │   │   │   ├── GameState.ts
    │   │   │   ├── Player.ts
    │   │   │   ├── Card.ts
    │   │   │   └── Zone.ts
    │   │   ├── engine/
    │   │   │   ├── PhaseManager.ts
    │   │   │   ├── PriorityStack.ts
    │   │   │   ├── CombatResolver.ts
    │   │   │   └── StateBasedEffects.ts
    │   │   ├── keywords/
    │   │   │   ├── KeywordRegistry.ts
    │   │   │   ├── flying.ts
    │   │   │   ├── reach.ts
    │   │   │   ├── trample.ts
    │   │   │   ├── stealth.ts
    │   │   │   ├── haste.ts
    │   │   │   ├── vigilance.ts
    │   │   │   ├── fortified.ts
    │   │   │   ├── siege.ts
    │   │   │   ├── spawn.ts
    │   │   │   ├── ward.ts
    │   │   │   └── phantom.ts
    │   │   ├── cards/
    │   │   │   ├── CardDefinition.ts
    │   │   │   └── EffectRegistry.ts
    │   │   └── ai/
    │   │       ├── RuleBasedBot.ts
    │   │       └── BoardEvaluator.ts
    │   └── package.json
    │
    ├── db/                           ← Drizzle schema + migrations
    │   ├── src/
    │   │   ├── schema/
    │   │   │   ├── users.ts
    │   │   │   ├── cards.ts
    │   │   │   ├── decks.ts
    │   │   │   ├── matches.ts
    │   │   │   ├── economy.ts
    │   │   │   ├── market.ts
    │   │   │   ├── iap.ts
    │   │   │   └── quests.ts
    │   │   └── index.ts
    │   └── package.json
    │
    └── types/                        ← Shared TypeScript types
        ├── src/
        │   ├── ws-messages.ts
        │   ├── api.ts
        │   └── game.ts
        └── package.json
```

---

## 13. Game Engine Architecture

### Card Definition Schema

```typescript
interface CardDefinition {
  id: string;                    // "nw_s1_001" — set prefix + number
  name: string;
  cost: number;                  // generic mana cost
  factionCost?: {                // optional faction-specific mana requirement
    faction: FactionId;
    amount: number;
  };
  type: 'unit' | 'building' | 'program' | 'relic';
  programSubtype?: 'instant' | 'sustained';  // programs only
  relicSubtype?: 'equipped' | 'passive';      // relics only
  subtypes: string[];            // e.g. ["Vampire", "Warrior"]
  atk?: number;                  // units always have ATK; buildings optionally
  hp: number;                    // all permanents have HP
  keywords: KeywordInstance[];   // keyword name + optional data (e.g. spawn target, ward N)
  abilities: AbilityDefinition[];
  rarity: 'common' | 'uncommon' | 'rare' | 'mythic' | 'legendary';
  faction: FactionId | 'neutral';
  setId: string;
  artKey: string;                // R2 CDN key: "cards/set1/nw_s1_001/v1.webp"
  artVersion: number;            // bump to bust CDN cache on art replacement
  flavourText: string;
  isLegal: {
    eternal: boolean;
    standard: boolean;
  };
}
```

### Keyword Registry Pattern

```typescript
interface KeywordHandler {
  keyword: string;
  // Only implement the hooks this keyword needs
  canBeBlocked?(attacker: CardInstance, blocker: CardInstance, state: GameState): boolean;
  canBlock?(blocker: CardInstance, attacker: CardInstance, state: GameState): boolean;
  onDamageCalculation?(params: DamageParams, state: GameState): DamageParams;
  onEnterBattlefield?(card: CardInstance, state: GameState): GameState;
  onBeginUpkeep?(card: CardInstance, state: GameState): GameState;
  onDestroyed?(card: CardInstance, state: GameState): GameState;
  onDeclareAttacker?(unit: CardInstance, state: GameState): GameState;
  onDealDamageToBuilding?(unit: CardInstance, building: CardInstance, damage: number, state: GameState): GameState;
  onDealDamageToLife?(unit: CardInstance, player: PlayerState, damage: number, state: GameState): GameState;
}

// Adding a new keyword never requires touching existing code:
KeywordRegistry.register({
  keyword: 'stealth',
  canBeBlocked: () => false      // always returns false — no buildings can block
});

KeywordRegistry.register({
  keyword: 'flying',
  canBeBlocked: (attacker, blocker) => blocker.hasKeyword('reach')
});
```

### Combat Resolver Flow

```typescript
function resolveCombat(state: GameState, attackers: CardId[], blockerMap: Record<CardId, CardId>): GameState {
  let newState = state;
  const damageMap = new Map<CardId, number>();

  for (const attackerId of attackers) {
    const attacker = getCard(state, attackerId);
    const blockerId = blockerMap[attackerId];

    if (blockerId) {
      const blocker = getCard(state, blockerId);
      // Unit damages building
      damageMap.set(blockerId, (damageMap.get(blockerId) ?? 0) + calculateDamage(attacker, blocker, state));
      // Building damages unit (if ATK > 0)
      if (blocker.atk && blocker.atk > 0) {
        damageMap.set(attackerId, (damageMap.get(attackerId) ?? 0) + calculateDamage(blocker, attacker, state));
      }
      // Trample overflow
      const blockerCurrentHp = blocker.currentHp - (damageMap.get(blockerId) ?? 0);
      if (attacker.hasKeyword('trample') && blockerCurrentHp < 0) {
        newState = dealDamageToLife(newState, blocker.controller === 'p1' ? 'p2' : 'p1', Math.abs(blockerCurrentHp));
      }
    } else {
      // Unblocked — Stealth is handled at block declaration (canBeBlocked check)
      newState = dealDamageToLife(newState, opponent(attacker.controller), attacker.atk ?? 0);
    }
  }

  // Apply all damage simultaneously
  for (const [cardId, damage] of damageMap) {
    newState = applyDamage(newState, cardId, damage);
  }

  // State-based effects
  return StateBasedEffects.check(newState);
}
```

---

## 14. Database Schema

```typescript
// packages/db/src/schema/

// ── USERS ──────────────────────────────────────────────────────────
export const users = pgTable('users', {
  id:            uuid('id').primaryKey().defaultRandom(),
  username:      text('username').notNull().unique(),
  email:         text('email').notNull().unique(),
  country:       text('country').notNull(),           // ISO 3166-1 alpha-2
  matchesPlayed: integer('matches_played').default(0),
  createdAt:     timestamp('created_at').defaultNow(),
  lastActiveAt:  timestamp('last_active_at'),
});

// ── CARD DEFINITIONS ───────────────────────────────────────────────
export const cardDefinitions = pgTable('card_definitions', {
  id:          text('id').primaryKey(),               // "nw_s1_001"
  name:        text('name').notNull(),
  setId:       text('set_id').notNull(),
  rarity:      text('rarity').notNull(),
  dataJson:    jsonb('data_json').notNull(),           // full CardDefinition
  artKey:      text('art_key').notNull(),
  artVersion:  integer('art_version').default(1),
  isActive:    boolean('is_active').default(true),
  legalEternal: boolean('legal_eternal').default(true),
  legalStandard: boolean('legal_standard').default(true),
});

// ── CARD INSTANCES ──────────────────────────────────────────────────
// Every card a player owns is one row
export const cardInstances = pgTable('card_instances', {
  id:           uuid('id').primaryKey().defaultRandom(),
  definitionId: text('definition_id').references(() => cardDefinitions.id),
  ownerId:      uuid('owner_id').references(() => users.id),
  isAltArt:     boolean('is_alt_art').default(false),
  cosmetics:    jsonb('cosmetics'),                   // card back override, frame override
  status:       text('status').default('owned'),      // owned | escrow | burned
  acquiredAt:   timestamp('acquired_at').defaultNow(),
});

// ── DECKS ───────────────────────────────────────────────────────────
export const decks = pgTable('decks', {
  id:        uuid('id').primaryKey().defaultRandom(),
  ownerId:   uuid('owner_id').references(() => users.id),
  name:      text('name').notNull(),
  format:    text('format').default('eternal'),       // eternal | standard
  deckCode:  text('deck_code'),                       // shareable code string
  isValid:   boolean('is_valid').default(false),
  updatedAt: timestamp('updated_at').defaultNow(),
});

export const deckCards = pgTable('deck_cards', {
  deckId:         uuid('deck_id').references(() => decks.id),
  cardInstanceId: uuid('card_instance_id').references(() => cardInstances.id),
  quantity:       integer('quantity').notNull(),
}, (t) => ({ pk: primaryKey({ columns: [t.deckId, t.cardInstanceId] }) }));

// ── MATCHES ─────────────────────────────────────────────────────────
export const matches = pgTable('matches', {
  id:         uuid('id').primaryKey().defaultRandom(),
  player1Id:  uuid('player1_id').references(() => users.id),
  player2Id:  uuid('player2_id').references(() => users.id).nullable(), // null = vs AI
  deck1Id:    uuid('deck1_id').references(() => decks.id),
  deck2Id:    uuid('deck2_id').references(() => decks.id).nullable(),
  winnerId:   uuid('winner_id').references(() => users.id).nullable(),
  mode:       text('mode').default('casual'),          // casual | ranked | ai
  startedAt:  timestamp('started_at').defaultNow(),
  endedAt:    timestamp('ended_at'),
  replayJson: jsonb('replay_json'),                    // full action log
});

// ── ECONOMY LEDGER ──────────────────────────────────────────────────
// Double-entry: every transaction writes ≥ 2 rows
export const ledgerEntries = pgTable('ledger_entries', {
  id:          uuid('id').primaryKey().defaultRandom(),
  userId:      uuid('user_id').references(() => users.id),
  amount:      integer('amount').notNull(),             // positive = credit, negative = debit
  currency:    text('currency').notNull(),              // shards | void_crystals | dust
  reason:      text('reason').notNull(),                // match_win | pack_purchase | market_sale | etc
  referenceId: text('reference_id'),                   // id of related entity
  createdAt:   timestamp('created_at').defaultNow(),
});
// Balance = SELECT SUM(amount) FROM ledger_entries WHERE user_id=x AND currency=y

// ── MARKET LISTINGS ─────────────────────────────────────────────────
export const marketListings = pgTable('market_listings', {
  id:             uuid('id').primaryKey().defaultRandom(),
  sellerId:       uuid('seller_id').references(() => users.id),
  cardInstanceId: uuid('card_instance_id').references(() => cardInstances.id).unique(),
  priceShards:    integer('price_shards').notNull(),
  status:         text('status').default('active'),     // active | sold | cancelled
  listedAt:       timestamp('listed_at').defaultNow(),
  soldAt:         timestamp('sold_at'),
  buyerId:        uuid('buyer_id').references(() => users.id).nullable(),
});

// ── IAP RECEIPTS ────────────────────────────────────────────────────
export const iapReceipts = pgTable('iap_receipts', {
  id:             uuid('id').primaryKey().defaultRandom(),
  userId:         uuid('user_id').references(() => users.id),
  platform:       text('platform').notNull(),           // android | ios | steam
  productId:      text('product_id').notNull(),
  transactionId:  text('transaction_id').notNull().unique(), // idempotency key
  revenuecatId:   text('revenuecat_id'),
  status:         text('status').default('pending'),    // pending | granted | refunded
  grantedAt:      timestamp('granted_at'),
  rawJson:        jsonb('raw_json'),
  createdAt:      timestamp('created_at').defaultNow(),
});

// ── DAILY QUESTS ────────────────────────────────────────────────────
export const quests = pgTable('quests', {
  id:           uuid('id').primaryKey().defaultRandom(),
  userId:       uuid('user_id').references(() => users.id),
  questType:    text('quest_type').notNull(),            // win_matches | play_buildings | etc
  target:       integer('target').notNull(),             // e.g. 2 for "win 2 matches"
  progress:     integer('progress').default(0),
  rewardShards: integer('reward_shards').notNull(),
  status:       text('status').default('active'),       // active | completed | claimed
  expiresAt:    timestamp('expires_at').notNull(),       // midnight UTC
  createdAt:    timestamp('created_at').defaultNow(),
});

// ── PACK OPENINGS ───────────────────────────────────────────────────
export const packOpenings = pgTable('pack_openings', {
  id:        uuid('id').primaryKey().defaultRandom(),
  userId:    uuid('user_id').references(() => users.id),
  packType:  text('pack_type').notNull(),
  cardsJson: jsonb('cards_json').notNull(),              // array of card instance IDs granted
  openedAt:  timestamp('opened_at').defaultNow(),
});
```

---

## 15. WebSocket Protocol

```typescript
// packages/types/src/ws-messages.ts

// Client → Server
export type ClientMessage =
  | { type: 'play_card'; cardInstanceId: string; targetZone: 'unit' | 'building'; targets?: string[]; seq: number }
  | { type: 'declare_attackers'; attackerIds: string[]; seq: number }
  | { type: 'declare_blockers'; blockerMap: Record<string, string>; seq: number } // attackerId → blockerId
  | { type: 'pass_priority'; seq: number }
  | { type: 'end_turn'; seq: number }
  | { type: 'mulligan'; take: boolean; seq: number }
  | { type: 'concede' }
  | { type: 'reconnect'; matchId: string; authToken: string }

// Server → Client
export type ServerMessage =
  | { type: 'state_update'; state: GameState; seq: number }
  | { type: 'action_rejected'; reason: string; clientSeq: number }
  | { type: 'match_start'; matchId: string; yourSide: 'p1' | 'p2'; initialState: GameState }
  | { type: 'match_end'; result: 'win' | 'loss' | 'draw'; shardsEarned: number }
  | { type: 'priority_update'; holder: 'p1' | 'p2' }
  | { type: 'timer_update'; secondsRemaining: number }
  | { type: 'opponent_reconnected' }
  | { type: 'opponent_disconnected'; secondsUntilForfeit: number }
```

---

## 16. API Routes

```
AUTH
POST   /auth/register          Register with email + password
POST   /auth/login             Login, returns JWT
POST   /auth/oauth/discord     Discord OAuth callback
POST   /auth/oauth/google      Google OAuth callback
GET    /auth/me                Current user from JWT

MATCH
POST   /match/vs-ai            Create AI match, returns matchId + ws URL
POST   /match/casual           Join casual matchmaking queue
DELETE /match/casual           Leave queue
GET    /match/:id/result       Match result after completion

CARDS & COLLECTION
GET    /cards                  All card definitions (cached, use Isar locally)
GET    /collection             Current player's card instances
GET    /collection/:cardId     Specific card instance detail

DECKS
GET    /decks                  All saved decks for current player
POST   /decks                  Create new deck
PUT    /decks/:id              Update deck
DELETE /decks/:id              Delete deck
GET    /decks/import/:code     Import deck from code string

ECONOMY
GET    /economy/balance        Current Shards, Void Crystals, Dust balances
GET    /economy/history        Transaction history (paginated)

SHOP
GET    /shop/products          All available products with prices
POST   /shop/buy-pack          Purchase pack with Shards
POST   /shop/craft             Craft a card with Dust
POST   /shop/disenchant        Disenchant cards for Dust

MARKET
GET    /market/listings        Browse active listings (filters: faction, type, rarity, price)
POST   /market/list            Create listing for a card
POST   /market/buy/:listingId  Purchase a listing
DELETE /market/list/:listingId Cancel own listing

QUESTS
GET    /quests                 Current daily quests and progress
POST   /quests/:id/claim       Claim completed quest reward

IAP
POST   /iap/webhook            RevenueCat webhook receiver (internal, not client-facing)

PROFILE
GET    /profile/:userId        Public profile (username, stats)
PUT    /profile                Update own profile (username, avatar cosmetic)
GET    /profile/friends        Friend list
POST   /profile/friends/:userId Add friend
DELETE /profile/friends/:userId Remove friend
POST   /profile/challenge/:userId Send direct match challenge
```

---

## 17. Compliance & Legal Checklist

### Required Before Play Store Submission
- [ ] Privacy policy hosted at a public URL
- [ ] Privacy policy covers: data collected, how used, third parties (RevenueCat, Google, Better Auth), deletion requests
- [ ] Terms of service hosted at a public URL
- [ ] Both links present in app and in Play Store listing
- [ ] IARC content rating questionnaire completed (violence, drug references)
- [ ] Pull rates for all pack types displayed in-app before purchase

### Required Before App Store Submission (iOS — Phase 8)
- [ ] Same privacy policy and terms as Android
- [ ] App Store age rating: 17+ (Frequent/Intense Violence, Drug References, Mature Themes)
- [ ] StoreKit configuration matches RevenueCat product IDs exactly

### Required Before Steam Submission
- [ ] Steam age rating tool completed
- [ ] PEGI 16 or equivalent rating obtained (required for Steam store page)
- [ ] Same privacy policy and ToS linked in Steam store page

### Regional Compliance

**Belgium and Netherlands:**
- [ ] Pack purchasing via Void Crystals (real money) disabled for accounts with country = BE or NL
- [ ] Restriction applied server-side on `POST /shop/buy-pack` — not just UI
- [ ] Clear in-app message explaining the restriction and local regulations
- [ ] Players in these regions can still earn packs via Shards (earned currency only)

**China:**
- [ ] Market (`/market/*`) returns 403 for accounts with country = CN
- [ ] Submit gacha odds to relevant Chinese regulatory body before CN launch
- [ ] Government approval required — this is a multi-month process; begin 6 months before desired CN launch
- [ ] Odds display in Chinese (simplified) and more prominent per local requirements

**All Regions:**
- [ ] Pull odds displayed before every pack purchase confirmation
- [ ] Odds are accurate — any change to gacha weights requires simultaneous odds update in UI
- [ ] Pity counter disclosed to players

### GDPR (EU Users)
- [ ] Account deletion endpoint removes all personal data within 30 days
- [ ] Data export endpoint available on request
- [ ] Cookie policy if any web presence is built alongside the app

---

## 18. Infrastructure & Docker

### `docker-compose.yml`

```yaml
version: '3.9'

services:
  caddy:
    image: caddy:2-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - api-server
      - game-server

  api-server:
    build:
      context: .
      dockerfile: services/api-server/Dockerfile
    environment:
      DATABASE_URL: postgresql://nullworld:${DB_PASSWORD}@postgres:5432/nullworld
      VALKEY_URL: redis://valkey:6379
      BETTER_AUTH_SECRET: ${AUTH_SECRET}
      REVENUECAT_WEBHOOK_SECRET: ${RC_SECRET}
      NODE_ENV: production
    depends_on:
      postgres:
        condition: service_healthy
      valkey:
        condition: service_started
    restart: unless-stopped

  game-server:
    build:
      context: .
      dockerfile: services/game-server/Dockerfile
    environment:
      DATABASE_URL: postgresql://nullworld:${DB_PASSWORD}@postgres:5432/nullworld
      VALKEY_URL: redis://valkey:6379
      NODE_ENV: production
    depends_on:
      postgres:
        condition: service_healthy
      valkey:
        condition: service_started
    restart: unless-stopped

  worker:
    build:
      context: .
      dockerfile: services/worker/Dockerfile
    environment:
      DATABASE_URL: postgresql://nullworld:${DB_PASSWORD}@postgres:5432/nullworld
      VALKEY_URL: redis://valkey:6379
      NODE_ENV: production
    depends_on:
      postgres:
        condition: service_healthy
      valkey:
        condition: service_started
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: nullworld
      POSTGRES_USER: nullworld
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U nullworld"]
      interval: 10s
      retries: 5
    restart: unless-stopped

  valkey:
    image: valkey/valkey:7-alpine
    volumes:
      - valkey_data:/data
    command: valkey-server --save 60 1 --loglevel warning
    restart: unless-stopped

volumes:
  postgres_data:
  valkey_data:
  caddy_data:
  caddy_config:
```

### `Caddyfile`

```caddyfile
nullworld.gg {
  handle /api/* {
    uri strip_prefix /api
    reverse_proxy api-server:3000
  }
  handle /ws/* {
    reverse_proxy game-server:3001
  }
}
```

### `.env` (never commit — keep in password manager)

```env
DB_PASSWORD=
AUTH_SECRET=
RC_SECRET=
```

### Operations Commands

```bash
# Start everything
docker compose up -d

# Run database migrations
docker compose exec api-server pnpm drizzle-kit migrate

# View logs
docker compose logs -f game-server
docker compose logs -f worker

# Update a single service without downtime
docker compose build api-server
docker compose up -d --no-deps api-server

# Database backup
docker compose exec postgres pg_dump -U nullworld nullworld \
  > backup_$(date +%Y%m%d_%H%M%S).sql

# Restore from backup
docker compose exec -T postgres psql -U nullworld nullworld < backup_file.sql
```

---

## 19. AI Coding Workflow

### CLAUDE.md (place at repo root)

```markdown
# Nullworld — AI Coding Context

## Project overview
Nullworld is a dark MTG-style TCG built with Flutter + Flame (client)
and TypeScript Hono/uWebSockets backend. Turborepo monorepo, pnpm workspaces.
Landscape-only orientation. Android priority platform.

## Critical rules — never break these
- Server is always authoritative on game state
- Client predicts locally via engine_mirror/, server confirms or corrects
- Ledger entries are double-entry — never update a balance field directly
- IAP grants are idempotent on transaction_id — always check before granting
- Cards in 'escrow' cannot be moved, played, or traded
- game-engine package must be pure TypeScript with zero I/O
- Keyword logic lives in keywords/ — never hardcode keyword behaviour in PhaseManager or CombatResolver
- Landscape-only orientation — never add portrait layout code

## Client conventions (Flutter/Dart)
- Dart 3.x, Flutter 3.x, Flame 1.18+
- No setState() in Flame game layer — use Flame component system only
- Riverpod providers for all Flutter widget state
- All server communication through ws_client.dart or api_client.dart
- Game actions always go through WsClient.send() — never mutate GameState directly
- Card components: apps/client/lib/game/components/
- UI screens: apps/client/lib/ui/screens/
- Shared types imported from packages/types — never redeclare in client

## Server conventions (TypeScript)
- TypeScript strict mode throughout — zero 'any' types
- Hono for HTTP (services/api-server)
- uWebSockets.js for WebSocket (services/game-server)
- Drizzle for all database operations — never raw SQL strings
- All DB schema in packages/db/src/schema/
- All game rules in packages/game-engine/ — never in service layer
- BullMQ jobs in services/worker/src/jobs/
- Region compliance middleware in services/api-server/src/middleware/region.ts

## Game rules (reference GDD)
- Two zones per player: UnitZone (offence only) and BuildingZone (defence only)
- Units attack, buildings block — units cannot block, buildings cannot attack
- No summoning sickness — units can attack immediately
- Damage is simultaneous in combat
- Attached Relics/Programs go to graveyard with their host
- Stealth: never blockable, canBeBlocked always returns false
- Spawn: fires onBeginUpkeep, places card directly onto battlefield (not hand)
- Auto-mana: turn number up to max 10, refreshes each Main Phase 1

## Build commands
- Client: flutter build apk/windows/linux
- Services: turbo build
- DB migrations: pnpm --filter @nullworld/db drizzle-kit migrate
- Tests: flutter test (client), turbo test (services)
- Dev: docker compose up -d (backend), flutter run (client)
```

### Effective prompting patterns

```
# Specific and file-aware — always reference exact file paths
"In apps/client/lib/game/components/card_component.dart, add a 
destroy() method that plays a scale-to-zero animation over 0.3s 
then calls removeFromParent()"

# Cross-package — name all affected files
"The ClientMessage type in packages/types/src/ws-messages.ts needs 
a new 'activate_ability' variant with fields: cardId (string), 
abilityIndex (number), targets (string[]). Also update the handler 
in services/game-server/src/message_router.ts and add a corresponding 
case in apps/client/lib/network/ws_client.dart"

# Engine rule — always reference the GDD or this plan
"In packages/game-engine/src/keywords/spawn.ts, implement the Spawn 
keyword's onBeginUpkeep hook. Spawn's data is in card.keywordData.spawn 
(a card definition ID). The hook should call putCardOntoBattlefield() 
with the card's controller and the spawn target. Spawn goes to the 
battlefield directly, not to hand."

# New keyword — use the registry pattern
"Add a new keyword 'Barrier [N]' to the keyword registry. Barrier 
prevents the first N damage from any single source. Unlike Ward which 
is per-turn, Barrier is permanent until consumed. Create 
packages/game-engine/src/keywords/barrier.ts and register it."
```

---

## 20. Key Decisions Log

Decisions made, rationale, and what was explicitly rejected. Update this whenever a significant decision is made. Never invent solutions without documenting the decision here.

| Decision | Choice | Reason | Rejected alternatives |
|---|---|---|---|
| Client framework | Flutter + Flame | No editor, code-only, native on all targets, AI-friendly | Godot (scene files break AI coding), Unity (licensing risk), SvelteKit (WebView ceiling) |
| Screen orientation | Landscape only | Board layout requires horizontal space | Portrait not feasible for two-zone board |
| Platform priority | Android first, then Steam, then iOS | iOS requires Mac/CI; Android is priority market | Simultaneous launch would stretch solo dev too thin |
| iOS builds | GitHub Actions macOS runner | No local Mac available | MacStadium (cost), skipping iOS entirely |
| Game rules authority | Server always authoritative | Prevents cheating; client predicts for feel | Client-authoritative (cheat risk), full server-wait (bad feel) |
| Summoning sickness | No summoning sickness | Faster, more aggressive gameplay; buildings already provide defence | Yes sickness (makes Haste less meaningful) |
| Mulligan | Full redraw once, no penalty | Accessibility; reduces non-games from bad hands | Vancouver mulligan (complex), no mulligan (unfun) |
| Multi-block | One building blocks one unit only | Clarity; buildings are valuable resources not to be sacrificed lightly | Multi-block (overpowered defence) |
| Building death | Relics/Programs go to graveyard with host | Simplicity; avoids floating attachments edge cases | Stay on field (complex state management) |
| Spawn trigger | Directly to battlefield | More impactful; makes buildings feel like production engines | To hand (weaker, less distinct from card draw) |
| Resource system | Auto-mana (Hearthstone style) | Accessibility; removes mana screw non-games; focus is on the two-zone system | Land cards (complexity, non-games), other (more complexity) |
| Win condition | Reduce life to 0 only | Clear, universally understood | Destroy last building (complex), destroy HQ (requires base mechanic) |
| Deck size | 40 cards minimum | Smaller than MtG (60) but larger than Hearthstone (30) — more consistency, less bloat | 30 (too consistent, reduces variance), 60 (too much filler needed for 80-card set) |
| Currency ledger | Double-entry, never stored balance | Prevents drift, full audit trail, required for market integrity | Stored balance field (can drift, hard to audit) |
| Market commission | 5% to platform | Sustains server costs; discourages price manipulation | No commission (no revenue), higher commission (player-unfriendly) |
| Battle pass | No battle pass | Player-friendly philosophy; milestone rewards instead | Battle pass (time pressure, pay-to-progress feel) |
| Starter decks | Choose 1 of 3, unlock others | Agency at start; incentivises playing to unlock | One fixed deck (no agency), buy starter decks (pay wall) |
| Priority timer | Undecided | Needs playtesting to feel right | — |
| Disconnect handling | Undecided | Need to know average match length from playtesting first | — |
| Faction mana sources | Undecided | Buildings or relics that tap for faction mana — need to determine before engine build | — |
