# Nullworld - AI Coding Context

## Project Overview
Nullworld is a dark, strategic digital collectible card game (DCCG) built around a unique two-zone battlefield system that separates offensive and defensive roles. This is a solo bootstrapped project targeting Android and Steam with 10-20 hrs/week development time.

## Architecture
- **Monorepo**: Turborepo + pnpm workspaces
- **Client**: Flutter 3.x + Flame 1.18+ (no game engine editor, pure Dart)
- **Backend**: Node.js services (Hono HTTP API, uWebSockets.js game server, BullMQ workers)
- **Database**: PostgreSQL 16 + Drizzle ORM + Valkey (Redis fork) for ephemeral data
- **Infrastructure**: Docker Compose, Caddy reverse proxy, Cloudflare R2 for assets

## Key Technical Decisions
1. **TypeScript game engine** on server, **Dart mirror** on client for prediction
2. **Immutable game state** - every function returns new state, never mutates
3. **Keyword registry pattern** - extensible plugin system for card abilities
4. **Server-authoritative** with client prediction and reconciliation
5. **Landscape-only** orientation (no portrait support)

## Game Design Pillars
1. Asymmetric roles: Units attack, Buildings defend (structural rule)
2. Production economy: Buildings generate resources over time
3. Mature depth: Dark themes, 16+ rating
4. Keyword extensibility: Registry pattern for new mechanics
5. Fair monetization: No pay-to-win, all cards obtainable through play

## Two-Zone System
```
top to bottom:
Opponent's hand (face down) — Building Zone — Unit Zone
Your Unit Zone — Building Zone — Your hand (face up)
```
- **Unit Zone**: Offensive only, cannot block
- **Building Zone**: Defensive only, cannot attack, generates resources

## Card Types
- **Unit**: Offensive, ATK/HP stats, summoning sickness
- **Building**: Defensive, HP (optional ATK), production effects
- **Program**: Spells (Instant = immediate, Sustained = attaches)
- **Relic**: Artifacts (Equipped = attaches, Passive = zone-wide)

## Turn Structure
1. Upkeep (spawn triggers, "beginning of turn" effects)
2. Draw (skip if hand at 8 cards)
3. Main Phase 1 (play cards, auto-mana refreshes)
4. Attack Step (Declare Attackers → Declare Blockers → Damage Resolution)
5. Main Phase 2
6. End Step (discard to 8 if over)

## Resource System
- **Auto-mana**: Turn 1 = 1 mana, Turn 2 = 2 mana, ..., Turn 10+ = 10 mana (max)
- Mana refreshes at start of Main Phase 1, unspent mana doesn't carry over
- Faction mana: Some cards require specific faction mana sources

## Factions (5 at launch)
1. **Void Syndicate** (Vampires, blood rituals) - Aggressive life drain
2. **Iron Dominion** (Military, fortifications) - Building networks, production
3. **Verdant Rot** (Toxic nature, plague) - Swarm, poison, attrition
4. **Rift Collective** (Dimensional rifts, psionics) - Control, disruption
5. **Ashborne** (Fire, chaos, demons) - High burst damage, high risk/reward

## Economy
- **Shards**: Earned through play, spent on packs and market
- **Void Crystals**: IAP only, spent on cosmetics and premium packs
- **Dust**: From disenchanting, used to craft specific cards
- **Market**: Player-to-player trading with 5% platform commission

## Development Phases
- **Phase 0** (Weeks 1-4): Repository, tooling, auth baseline
- **Phase 1** (Weeks 5-12): TypeScript game engine
- **Phase 2** (Weeks 13-24): Flutter board UI, 80 cards, AI, tutorial
- **Phase 3** (Weeks 25-34): Economy, market, packs, dust, quests
- **Phase 4** (Weeks 35-42): Android, Steam, Steam Deck builds
- **Phase 5** (Weeks 43-50): Closed alpha
- **Phase 6** (Weeks 51-60): Open beta
- **Phase 7** (Weeks 61-68): Launch
- **Phase 8** (Months 17-22): Post-launch, Set 2, ranked, iOS

## Code Patterns

### Immutable State Updates
```typescript
// Always return new state, never mutate
function playCard(state: GameState, cardId: string, playerId: string): GameState {
  return {
    ...state,
    players: {
      ...state.players,
      [playerId]: {
        ...state.players[playerId],
        hand: state.players[playerId].hand.filter(c => c.id !== cardId)
      }
    }
  };
}
```

### Keyword Registration
```typescript
KeywordRegistry.register({
  keyword: 'flying',
  canBeBlocked: (attacker, blocker) => blocker.hasKeyword('reach')
});
```

### State Reconciliation
```typescript
// Client predicts, server corrects
clientState = clientEngine.applyAction(clientState, action);
// After server response:
clientState = reconcile(clientState, serverState);
```

## Important Constraints
1. **Strict TypeScript**: Zero `any` types in game-engine package
2. **Test coverage**: Minimum 80% for game-engine
3. **No mutations**: All state updates must be immutable
4. **Server authority**: Client is prediction only, server is truth
5. **No scene files**: All Flame rendering in code only
6. **Landscape only**: AndroidManifest and Flutter config locked

## Compliance Notes
- Pull rates displayed on every pack purchase (required by Apple/Google)
- Belgium/Netherlands: Void Crystals cannot purchase packs
- China: Government approval required, odds displayed prominently
- PEGI 16 / USK 16 / ESRB rating required

## Environment Variables
See `.env.example` for required variables. Never commit secrets.

## Getting Started
```bash
# Install dependencies
pnpm install

# Start development
pnpm dev

# Build all packages
pnpm build

# Run tests
pnpm test
```

## Questions?
- Check `nullworld-gdd.md` for full game design
- Check `nullworld-production-plan.md` for detailed timeline
- Review code comments for specific implementation details
