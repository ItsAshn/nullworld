# Nullworld — Game Design Document

**Developer:** Ashn Interactive  
**Version:** 0.2  
**Status:** Pre-Production  
**Platforms:** Android (priority) · iOS (future) · Windows/Steam · Steam Deck  
**Genre:** Digital Collectible Card Game  
**Target Rating:** PEGI 16 / USK 16  
**Orientation:** Landscape only

---

## Table of Contents

1. [Vision](#1-vision)
2. [Core Design Pillars](#2-core-design-pillars)
3. [The Two-Zone System](#3-the-two-zone-system)
4. [Card Types](#4-card-types)
5. [Turn Structure](#5-turn-structure)
6. [Combat System](#6-combat-system)
7. [Resource System](#7-resource-system)
8. [Keyword System](#8-keyword-system)
9. [Factions](#9-factions)
10. [Win Condition](#10-win-condition)
11. [Deck Construction](#11-deck-construction)
12. [Starter Experience](#12-starter-experience)
13. [Economy & Monetisation](#13-economy--monetisation)
14. [Compliance](#14-compliance)
15. [Board Layout](#15-board-layout)
16. [Thematic Direction](#16-thematic-direction)
17. [Content Roadmap](#17-content-roadmap)
18. [Open Design Questions](#18-open-design-questions)

---

## 1. Vision

Nullworld is a dark, strategic digital collectible card game built around a two-zone battlefield that fundamentally separates offensive and defensive roles. Where most TCGs treat the battlefield as a single contested space, Nullworld forces players to make asymmetric strategic decisions — committing resources to attack _or_ defence, never both simultaneously with the same card type.

The game targets players who want MTG-level strategic depth with a fresh structural twist, wrapped in a mature dark aesthetic that does not soften its themes. Monetisation exists to sustain the game long-term, not to extract maximum revenue.

---

## 2. Core Design Pillars

### Pillar 1 — Asymmetric Roles

Units attack. Buildings defend. This is not a preference — it is a structural rule enforced by the two-zone system. Every deck-building decision is shaped by how much a player invests in offence versus defence.

### Pillar 2 — The Production Economy

Buildings are not passive walls. They generate resources — units, cards, mana, effects — over time. Destroying an opponent's buildings is economic warfare, not just damage mitigation. A protected building network is an engine that compounds over time.

### Pillar 3 — Mature Depth

Nullworld does not soften its themes. The world is dark. Factions are morally grey to sinister. Card art, mechanics, and flavour text reflect violence, dark rituals, and disturbing imagery appropriate to a 16+ audience.

### Pillar 4 — Keyword Extensibility

The keyword system is an expandable registry, not a hardcoded list. Every new set can introduce new keywords that interact with any combination of zones, card types, timings, and existing keywords. The engine supports this without modifying core logic.

### Pillar 5 — Fair Monetisation

No pay-to-win. Cosmetics are purely visual. Every card is obtainable through play. The market and dust/craft system guarantee any card is accessible without spending real money. Spending only accelerates collection building.

---

## 3. The Two-Zone System

This is Nullworld's defining mechanical innovation.

### Battlefield Layout (per player)

```
top to bottom:
Opptonents hand (face down) — Building Zone — Unit Zone
Your Unit Zone — Building Zone — Your hand (face up)
```

The unit zones face each other across the centre. Buildings sit between the units and the hand. The hand slightly overlaps the building zone when needed on smaller screens.

### Zone Rules

**Unit Zone:**

- Units are placed here when played
- Units attack during your attack step
- Units cannot block — they are purely offensive
- No maximum unit count
- Units without Haste have summoning sickness — they cannot attack the turn they enter play

**Building Zone:**

- Buildings are placed here when played
- Buildings block attacking units during the opponent's attack step
- Buildings cannot attack
- Buildings may have passive effects, triggered effects, and production effects
- No maximum building count
- Buildings do not exhaust when blocking — they can block every turn unless tapped by an effect

### Key Strategic Tension

A player who fills their unit zone has strong offence and no defence. A player who invests heavily in buildings has strong defence but weak offence. This tension is the central decision space of every game of Nullworld.

---

## 4. Card Types

### Unit

The primary offensive card type. Placed in the Unit Zone.

**Stats:** ATK (attack power) and HP (hit points)  
**Role:** Attacks during your attack step. Cannot block.  
**Death:** Destroyed when HP reaches 0. Goes to graveyard.  
**Summoning sickness:** Cannot attack the turn it is played, unless it has the Haste keyword.

```
┌──────────────────────────────┐
│ [FACTION]     UNIT NAME      │
│                              │
│         [CARD ART]           │
│                              │
│  Unit — [Subtype]            │
│  ────────────────────────    │
│  [Effect text]               │
│  [Keywords]                  │
│  ────────────────────────    │
│  [Flavour text]              │
│                    ATK / HP  │
│                      3 / 2   │
│  Cost: 4                     │
└──────────────────────────────┘
```

### Building

The primary defensive card type. Placed in the Building Zone.

**Stats:** HP (required). ATK (optional — some buildings can deal damage when blocking).  
**Role:** Blocks attacking units. Cannot attack.  
**Death:** Destroyed when HP reaches 0. Goes to graveyard. All attached Relics and Programs go to graveyard simultaneously.  
**Production:** Buildings may have a Spawn trigger that fires at the beginning of your next turn, placing a card directly onto the battlefield.

```
┌──────────────────────────────┐
│ [FACTION]   BUILDING NAME    │
│                              │
│         [CARD ART]           │
│                              │
│  Building — [Subtype]        │
│  ────────────────────────    │
│  Spawn: [card name]          │
│  Passive: [effect]           │
│  [Keywords]                  │
│  ────────────────────────    │
│  [Flavour text]              │
│             ATK (opt) / HP   │
│                    — / 5     │
│  Cost: 3                     │
└──────────────────────────────┘
```

### Program

Spell and enchantment effects. Two subtypes:

**Instant Program:** Played at instant speed during any priority window. Resolves and goes to graveyard.  
**Sustained Program:** Attaches to a target Unit or Building. Effect persists while host is alive. Goes to graveyard when host is destroyed.

### Relic

Artifact and equipment effects. Two subtypes:

**Equipped Relic:** Attaches to a specific Unit or Building. Grants stat modifications or abilities. Goes to graveyard when host is destroyed.  
**Passive Relic:** Free-standing. Affects a zone, all units, all buildings, or both players. Not attached to a specific card.

---

## 5. Turn Structure

```
START OF TURN
│
├── UPKEEP
│   ├── Spawn triggers resolve (cards placed directly onto battlefield)
│   ├── All "beginning of turn" effects resolve
│   └── Priority window — both players may play Instant Programs
│
├── DRAW
│   └── Active player draws 1 card
│       (If hand is already at 8, no card is drawn — not a loss condition)
│
├── MAIN PHASE 1
│   ├── Mana refreshes to current turn number (max 10)
│   ├── Active player may play any number of cards from hand
│   ├── Active player may activate tap abilities
│   └── Priority window active throughout
│
├── ATTACK STEP
│   ├── a. DECLARE ATTACKERS
│   │   ├── Active player selects which units attack
│   │   ├── Only units without summoning sickness may attack
│   │   ├── Declared attackers are committed — cannot be recalled
│   │   └── Priority window
│   │
│   ├── b. DECLARE BLOCKERS
│   │   ├── Defending player assigns buildings to block specific attacking units
│   │   ├── One building blocks one unit only — no multi-block
│   │   ├── Unassigned attackers will deal damage to life total
│   │   └── Priority window
│   │
│   └── c. DAMAGE RESOLUTION
│       ├── Each blocked unit deals ATK to its blocking building's HP
│       ├── Each blocking building deals ATK (if any) to its blocked unit's HP
│       ├── Damage is simultaneous
│       ├── Each unblocked unit deals ATK to opponent's life total
│       ├── State-based effects: units/buildings at 0 HP are destroyed
│       └── Attached Relics/Programs go to graveyard with their host
│
├── MAIN PHASE 2
│   ├── Active player may play more cards
│   ├── Active player may activate tap abilities
│   └── Priority window active throughout
│
└── END STEP
    ├── "At end of turn" effects resolve
    ├── Active player discards down to 8 cards if over maximum
    └── Turn passes to opponent
```

### Priority System

Nullworld uses a full MTG-style priority stack:

- Either player may play Instant Programs or activate instant-speed abilities when they hold priority
- Priority passes back and forth between players
- When both players pass priority consecutively, the top of the stack resolves
- After each resolution, priority returns to the active player
- Priority timer: **undecided** — when it expires, the current priority holder auto-passes
- Priority applies in all phases except Draw and Damage Resolution

### Mulligan

- Before the game begins, each player looks at their opening 6-card hand
- A player may declare a mulligan — their hand is shuffled back into their deck and they draw a fresh 6 cards
- Mulligan is free — no penalty, no card reduction
- Each player may mulligan exactly once
- Mulligan declaration is simultaneous — neither player knows if the opponent mulliganed until after both have decided

---

## 6. Combat System

### Attack Declaration

- Active player selects any number of units from their Unit Zone to attack
- Units with summoning sickness (entered play this turn) cannot attack unless they have Haste
- All declared attackers attack simultaneously

### Block Declaration

- Defending player assigns buildings from their Building Zone as blockers
- One building may block one attacking unit — no multi-block
- A single attacking unit can only be blocked by one building
- Buildings do not tap when blocking

### Damage Resolution

```
For each blocked combat pair:
  Attacking unit deals its ATK as damage to blocking building's HP
  Blocking building deals its ATK (if ATK > 0) as damage to attacking unit's HP
  Both sides resolve simultaneously

For each unblocked attacking unit:
  Unit deals its ATK directly to opponent's life total

State-based effects:
  Any unit or building at HP ≤ 0 is destroyed and moved to graveyard
  Any Relics or Programs attached to a destroyed card go to graveyard simultaneously
```

### Combat Keyword Interactions

**Flying:** Unit can only be blocked by a building with the Reach keyword. If the defending player has no Reach building available, the flying unit cannot be blocked and deals damage to life total directly.

**Stealth:** Unit cannot be blocked under any circumstances. Always deals its ATK to the opponent's life total. Cannot be countered or intercepted by any building type. Can still be targeted by Instant Programs.

**Trample:** If the blocking building's HP is less than the attacking unit's ATK, excess damage carries over to the opponent's life total. Example: Unit ATK 5 attacks a building with HP 3. Building is destroyed, 2 damage hits life total.

**Phantom:** Unit takes no damage from buildings during combat. Still destroys the building if it deals enough damage.

**Siege:** When this unit deals damage to a building, deal 1 additional damage to the opponent's life total simultaneously.

---

## 7. Resource System

### Auto-Mana

Nullworld uses an auto-mana system for pacing and accessibility:

```
Turn 1:   1 mana
Turn 2:   2 mana
Turn 3:   3 mana
...
Turn 10+: 10 mana (maximum, does not increase further)
```

- Mana fully refreshes at the start of Main Phase 1 each turn
- Unspent mana does not carry over to the next turn
- Some buildings and effects can grant bonus mana for the current turn only
- Some buildings can permanently increase a player's mana maximum (above 10)

### Faction Mana Identity

Each faction has a mana identity. Cards may require faction-specific mana:

- **Generic cost** — paid with mana from any source
- **Faction cost** — requires mana produced by that faction's sources (buildings or relics that tap for faction mana)

A deck with only generic cards requires no faction mana sources. A deck using powerful faction-specific effects needs faction mana producers — typically faction-aligned buildings or relics.

Mixed-faction decks trade some power ceiling for flexibility. Mono-faction decks access the most powerful single-faction cards including faction Legendaries.

---

## 8. Keyword System

The keyword system is built as an **expandable plugin registry**. Each keyword is a self-contained module implementing only the interaction hooks relevant to it. New keywords added in future sets register via the same interface without modifying core engine code.

### Interaction Hooks (extensible)

```
onDeclareAttacker       — fires when a unit is declared as an attacker
onDeclareBlocker        — fires when a building is assigned as a blocker
canBeBlocked            — determines if this unit can be blocked at all
canBlock                — determines if this building can block this unit
onDamageCalculation     — modifies damage values before resolution
onEnterBattlefield      — fires when card enters play
onBeginUpkeep           — fires at start of controller's turn (Spawn triggers here)
onDestroyed             — fires when card is destroyed
onDealDamageToBuilding  — fires when unit damages a building (Siege triggers here)
onDealDamageToLife      — fires when unit damages life total
```

New hooks can be added as future keywords require them, without breaking existing keyword implementations.

### Launch Keywords

| Keyword       | Applies to      | Effect                                                                       |
| ------------- | --------------- | ---------------------------------------------------------------------------- |
| **Flying**    | Unit            | Can only be blocked by buildings with Reach                                  |
| **Reach**     | Building        | Can block Flying units                                                       |
| **Trample**   | Unit            | Excess combat damage carries over to opponent's life total                   |
| **Stealth**   | Unit            | Cannot be blocked by any building. Always deals damage to life total         |
| **Haste**     | Unit            | Can attack the turn it is played — ignores summoning sickness                |
| **Vigilance** | Building        | Does not tap when activating abilities                                       |
| **Fortified** | Building        | +2 HP permanent bonus. Can appear multiple times on the same card            |
| **Siege**     | Unit            | When this unit deals damage to a building, deal 1 extra damage to life total |
| **Spawn [X]** | Building        | At the beginning of your turn, place card X directly onto the battlefield    |
| **Ward [N]**  | Unit / Building | The first N damage dealt to this card each turn is prevented                 |
| **Phantom**   | Unit            | This unit takes no damage from buildings during combat                       |

### Design Rules for Future Keywords

- Every keyword must register via `KeywordRegistry.register()` — never hardcode
- A keyword may implement any subset of the available hooks — only what it needs
- Keywords that interact with each other must document that interaction explicitly
- New hooks may be added to the registry interface — existing keywords are not affected

---

## 9. Factions

Nullworld launches with 5 factions. Decks may include cards from any combination of factions, subject to faction mana requirements on individual cards.

### Faction 1 — The Void Syndicate

**Theme:** Vampires, blood rituals, dark magic, necromancy  
**Playstyle:** Aggressive life drain, sacrifice mechanics, graveyard recursion  
**Unit identity:** Fast, low-HP vampiric units with Stealth  
**Building identity:** Blood Shrines that drain opponent life each upkeep  
**Signature mechanics:** Drain (deal damage, gain that much life), Reanimate (return card from graveyard to play)  
**Flavour:** _"We do not die. We merely return, hungrier."_

### Faction 2 — The Iron Dominion

**Theme:** Military industry, fortifications, discipline, mechanised warfare  
**Playstyle:** Strong building network, unit production engines, late-game dominance  
**Unit identity:** Armoured infantry, high HP, slow but durable  
**Building identity:** Barracks that Spawn soldiers, Turrets with ATK values  
**Signature mechanics:** Fortified, Spawn, Vigilance  
**Flavour:** _"The wall does not tire. The wall does not fear."_

### Faction 3 — The Verdant Rot

**Theme:** Toxic nature, plague, mutated organisms, biological decay  
**Playstyle:** Flooding the board with cheap units, poison accumulation, attrition  
**Unit identity:** Swarm units — low cost, low stats, high quantity  
**Building identity:** Spore Vents that deal 1 damage to all enemy units each upkeep  
**Signature mechanics:** Poison (accumulating damage counters), Regenerate (return to play with 1 HP once)  
**Flavour:** _"Everything rots. We simply accelerate the process."_

### Faction 4 — The Rift Collective

**Theme:** Dimensional rifts, psionics, reality manipulation, cults  
**Playstyle:** Control, card draw, disruption, tempo plays  
**Unit identity:** Psionic units with disruptive abilities, low ATK but high utility  
**Building identity:** Rift Gates generating card draw, Psionic Towers countering Programs  
**Signature mechanics:** Phase (temporarily exile a card, returns next upkeep), Nullify (counter a Program on the stack)  
**Flavour:** _"Reality is a suggestion. We stopped taking suggestions."_

### Faction 5 — The Ashborne

**Theme:** Fire, chaos, demons, explosive destruction  
**Playstyle:** High burst damage, direct damage spells, high risk — high reward  
**Unit identity:** High ATK, low HP, Trample, Haste  
**Building identity:** Hellforges buffing unit ATK, Fire Towers dealing direct damage  
**Signature mechanics:** Ignite (deal damage to all units), Haste, Trample  
**Flavour:** _"Burn it down. We'll sort the ashes later."_

---

## 10. Win Condition

A player loses when their **life total reaches 0 or less**.

- Starting life total: **30**
- Damage sources: unblocked attacking units, Trample overflow, direct damage Programs, building drain effects, Poison counters
- No alternative win conditions at launch

---

## 11. Deck Construction

| Rule                    | Value                                                       |
| ----------------------- | ----------------------------------------------------------- |
| Minimum deck size       | 40 cards                                                    |
| Maximum deck size       | No upper limit                                              |
| Maximum copies per card | 3                                                           |
| Legendary cards         | Maximum 1 copy per deck                                     |
| Starting hand           | 6 cards                                                     |
| Maximum hand size       | 8 cards                                                     |
| Mulligan                | Once, full redraw, no penalty                               |
| Formats                 | Eternal (all cards legal) and Standard (2 most recent sets) |

### Deck Codes

Players can export and share decks as a code string. Importing a code populates the deck builder with the card list. Cards not owned are flagged but the deck can still be saved and edited.

---

## 12. Starter Experience

### Onboarding Flow

```
1. First launch
   └── Skippable intro cinematic

2. Tutorial — 3 guided matches vs scripted AI
   ├── Match 1: Mana system, playing units, attacking
   ├── Match 2: Buildings, blocking, combat damage and death
   └── Match 3: Programs, Relics, priority window, stack

3. Starter deck selection — choose 1 of 3:
   ├── "Iron Wall"   — Iron Dominion  — building-heavy control playstyle
   ├── "Void Rush"   — Void Syndicate — aggressive fast units with drain
   └── "Ember Tide"  — Ashborne      — high damage burst and direct burn

4. Selected deck granted immediately

5. Unlocks: Casual matchmaking, vs AI, collection, deck builder

6. Progression unlocks:
   ├── After 5 matches  → second starter deck choice
   └── After 15 matches → third starter deck choice
```

### Starter Deck Design Rules

- 40 cards each, all Common and Uncommon rarity only
- Fully playable and functional, intentionally not competitive
- Each deck clearly demonstrates its faction's core mechanic loop
- No cards that require faction mana the deck cannot produce

---

## 13. Economy & Monetisation

### Design Philosophy

Monetisation exists to sustain server costs and fund new content. Every card is obtainable without spending real money. Spending real money only accelerates collection building or provides cosmetics.

### Currencies

| Currency          | Earned by                    | Spent on                          |
| ----------------- | ---------------------------- | --------------------------------- |
| **Shards**        | Match wins, daily quests     | Packs, market purchases, crafting |
| **Void Crystals** | IAP only                     | Cosmetics, premium packs          |
| **Dust**          | Disenchanting unwanted cards | Crafting specific cards           |

### Daily Quests

- 3 quests available per day, refresh at midnight UTC
- Examples: "Win 2 matches", "Play 5 Buildings", "Deal 20 damage with units", "Play a card from each type"
- Rewards: 25–75 Shards per quest depending on difficulty
- Quests are account-level, not deck-specific

### Shard Rewards

- Win a match: 15 Shards
- Lose a match: 5 Shards

### Pack System

**Standard Pack — 5 cards:**

| Slot      | Contents                                              |
| --------- | ----------------------------------------------------- |
| Slots 1–3 | Common                                                |
| Slot 4    | Uncommon                                              |
| Slot 5    | Rare (80%) or Mythic (20%)                            |
| Any slot  | 5% chance of becoming an Alt Art version of that card |

**Guaranteed Pull Rates (displayed in UI on every pack):**

| Rarity   | Rate per pack  |
| -------- | -------------- |
| Common   | ~3 per pack    |
| Uncommon | ~1 per pack    |
| Rare     | ~0.8 per pack  |
| Mythic   | ~0.2 per pack  |
| Alt Art  | ~0.05 per pack |

**Pity System:**

- No Mythic in 10 packs → Mythic guaranteed in pack 10
- Pity counter persists across sessions, displayed to the player
- Counter resets when a Mythic is opened

### Dust & Craft System

| Rarity   | Disenchant | Craft cost                |
| -------- | ---------- | ------------------------- |
| Common   | 5 dust     | 40 dust                   |
| Uncommon | 10 dust    | 100 dust                  |
| Rare     | 20 dust    | 300 dust                  |
| Mythic   | 100 dust   | 1200 dust                 |
| Alt Art  | 400 dust   | Not craftable — pull only |

### Player-to-Player Market

- Players list card instances for Shards
- Platform takes 5% commission on every sale
- Listed cards move to escrow — cannot be used in decks or traded until listing is cancelled
- Market not available in Belgium, Netherlands, or China

### Cosmetics

Available for Void Crystals only. No gameplay effect.

- Card backs
- Card frames / borders
- Board / playmat skins
- Avatar / profile icons
- Emotes
- Player titles / badges
- Alt Art cards (pulled from packs — cannot be purchased directly)

### IAP Products

| Product              | Contents                    | Notes                         |
| -------------------- | --------------------------- | ----------------------------- |
| Starter Bundle       | 5 packs + 200 Void Crystals | First purchase only, one-time |
| Small Crystals       | 200 Void Crystals           |                               |
| Medium Crystals      | 750 Void Crystals           |                               |
| Large Crystals       | 2200 Void Crystals          |                               |
| Individual cosmetics | Specific item               | Priced per item               |

---

## 14. Compliance

### Loot Box Regulations

| Region      | Requirement                                                 | Implementation                                                                                                    |
| ----------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Belgium     | Real-money loot boxes banned                                | Void Crystals cannot purchase packs in BE. Packs only buyable with earned Shards.                                 |
| Netherlands | Same as Belgium                                             | Same restriction applied to NL accounts.                                                                          |
| China       | Gacha requires government approval + mandatory odds display | Odds displayed prominently in all regions. Market disabled for CN accounts. Submit for approval before CN launch. |
| All regions | Apple and Google require odds display                       | All pull rates shown on pack purchase screen before confirmation.                                                 |

### Age Rating Submissions

- PEGI 16 — violence, drug references, disturbing content
- USK 16
- ESRB — submit for rating before Steam launch
- Google Play content rating — IARC questionnaire
- App Store age rating — 17+ (select: Frequent/Intense Violence, Drug References, Mature Themes)

### Region Detection

- Account registration requires country selection
- IP-based geo-check as secondary verification
- Mismatched country and IP flagged for manual review
- Compliance restrictions applied at account level, not device level

---

## 15. Board Layout

Landscape orientation only. No portrait support.

```
┌──────────────────────────────────────────────────────────────────────┐
│  [Opp Avatar + Name]  [Life: 30]  [Deck count]  [Mana: 4/7]  [Menu] │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                   OPPONENT UNIT ZONE                           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                 OPPONENT BUILDING ZONE                         │  │
│  │  ░░░░░░░░░░░  [Opponent hand — face down, count shown]         │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│                    [ STACK / PRIORITY INDICATOR ]                    │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  [Your hand — face up, slightly overlapping building zone]     │  │
│  │                   YOUR BUILDING ZONE                           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                      YOUR UNIT ZONE                            │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  [Your Avatar] [Life: 30] [Mana: ●●●●○○○]  [End Turn]  [Pass Prio]  │
└──────────────────────────────────────────────────────────────────────┘
```

### UI Rules

- Your hand is always visible to you, face-up, slightly overlapping your building zone
- Opponent's hand is face-down, card count visible only
- Tap a card in hand to preview at full size before playing
- Drag from hand to zone to play a card
- During attack step: tap units to declare attackers
- During block step: drag buildings onto attacking unit arrows to assign blockers
- Stack shown as a vertical list in the centre — most recent effect on top
- Priority indicator clearly shows whose priority it currently is
- Mana shown as individual crystal icons — filled vs empty

---

## 16. Thematic Direction

### World

Nullworld is a dying multiverse — a collection of fractured realms held together by the Null, a primordial void energy that simultaneously destroys and sustains. Each faction has a different relationship to the Null and fights to control or exploit it.

### Tone

- Dark, mature, morally grey throughout
- Violence is visceral, not comedic
- Drug use and ritual themes are present in Void Syndicate faction
- Sexual content is absent — darkness is expressed through violence, horror, and nihilism
- Not grimdark purely for shock value — the darkness is thematically purposeful

### Art Direction

- Art style already defined by developer — see separate art bible
- AI-generated placeholder art during development
- Art systematically replaced with commissioned work as budget allows
- Alt Art cards feature alternative visual interpretations of the same card's canonical moment
- Alt Art is never a reskin — it must depict the same event or character from a different angle or style

### Flavour Text

- Every card has flavour text
- Flavour text is considered canon lore
- The collective card set of Set 1 tells the story of the Null Genesis — the first contact between the factions and the Null
- No fourth-wall-breaking or humorous flavour text — tone is always serious

---

## 17. Content Roadmap

### Launch — Set 1: "Null Genesis"

- 80 cards across 5 factions
- ~16 cards per faction
- ~15 neutral cards
- Casual 1v1 matchmaking
- vs AI (standard difficulty)
- 3 starter decks (2 unlockable)
- Tutorial
- Collection, deck builder, market, pack opening, dust/craft
- Friend list, direct challenges
- Daily quests
- Android launch, Steam launch

### Set 2 (Month 4–5 post-launch)

- 60 new cards
- 2 new keywords
- Ranked 1v1 with ELO
- iOS launch

### Set 3 (Month 9–10 post-launch)

- 60 new cards
- Draft / limited format
- Replay viewer
- Seasonal milestone rewards (no battle pass)

### Set 4 (Month 14–15 post-launch)

- 80 new cards (major expansion)
- Possible 6th faction
- In-client tournament bracket system
- Standard format officially tracked alongside Eternal

---

## 18. Open Design Questions

These items are undecided and must be resolved before the relevant system is built:

| Question                                                  | Status    | Target decision by     |
| --------------------------------------------------------- | --------- | ---------------------- |
| Priority timer duration                                   | Undecided | Before Phase 2 Week 19 |
| Disconnect handling — grace period before win awarded     | Undecided | Before Phase 2 Week 13 |
| Exact Shard costs for packs                               | Undecided | Before Phase 3 Week 27 |
| Exact Void Crystal costs for cosmetics                    | Undecided | Before Phase 3 Week 34 |
| Faction mana identity — exact mana symbol names           | Undecided | Before Phase 1 Week 11 |
| Whether buildings can tap for mana (faction mana sources) | Undecided | Before Phase 1 Week 8  |

---

_Document maintained by Ashn Interactive. Update with every design decision. Never invent solutions without documenting the decision here._
