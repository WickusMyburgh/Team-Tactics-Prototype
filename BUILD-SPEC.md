# Combat Prototype — Build Spec

**Purpose:** Test whether the core combat is fun and whether two known design risks are fatal. This is a throwaway test rig, not the game.

**Explicitly out of scope:** Story mode, character unlocks, gear, battle pass, accounts, matchmaking, online play, art, animation, sound, mobile packaging, backend of any kind.

---

## Technical Requirements

- **Single HTML file.** All CSS and JavaScript inline. No build step, no npm, no framework, no dependencies.
- Must run by opening the file in a browser, and must work when served from GitHub Pages.
- Must work on a phone browser in landscape. Touch targets minimum 44px.
- No localStorage, no network calls, no external assets.
- Characters are coloured rectangles with text labels. No images.

---

## Game Rules

### Setup
Two teams of four. Each team picks four characters from the five classes. **Duplicates are allowed** — a team may be four Fighters.

Both teams sit in a single horizontal line facing each other. There is no positioning: any character may target any enemy. There are no rows, lanes, or formations.

### Round Structure
Each round:
1. Player A assigns an action to all four of their characters.
2. Player B assigns an action to all four of their characters.
3. All eight actions resolve.
4. Next round.

Every character acts every round. No character is ever skipped.

### Resolution Order
1. **Defensive actions resolve first**, regardless of Speed. (Tank Guard.)
2. **All other actions resolve in descending Speed order.** Ties resolve in favour of the team that did not act first last round; on round 1, coin flip, shown in the log.
3. A character that dies before its action resolves does not act.

### Victory
The match ends only when every character on one team is dead. There is no turn limit and no timer.

---

## Classes

| Class | HP | Speed | Damage | Special |
|---|---|---|---|---|
| Fighter | 45 | 6 | 12 | — |
| Mage | 20 | 7 | 18 | — |
| Tank | 65 | 2 | 9 | Takes 3 less from every hit. Guard. |
| Healer | 35 | 5 | 4 | Mend, 6 charges |
| Rogue | 25 | 10 | 0 | 5 dodge charges. Applies status effects. |

### Actions Available

**Fighter** — Attack one enemy.

**Mage** — Attack one enemy.

**Tank** — Attack one enemy, OR **Guard**: for this round, all damage aimed at one chosen ally is dealt to the Tank instead. Tank's own damage reduction applies to absorbed damage.

**Healer** — Attack one enemy, OR **Mend**: restore 12 HP to one ally, spending one of six charges. Cannot exceed maximum HP. When all six charges are spent, Mend is unavailable for the rest of the match.

**Rogue** — Deals no damage. Applies one status effect to one enemy, lasting until the end of the next round:
- **Expose** — target takes 5 extra damage from every hit
- **Weaken** — target deals 5 less damage
- **Silence** — target cannot Mend or Guard next round *(3-round cooldown)*

### Dodge
Each attack aimed at the Rogue consumes one dodge charge and deals zero damage. When all five charges are spent, the Rogue takes damage normally. Charges do not regenerate. Area effects do not exist in this build, so every attack consumes exactly one charge.

### Damage
All damage is exact. **No random numbers anywhere** — no crit chance, no hit chance, no damage ranges. The same inputs must always produce the same outcome.

Order of calculation: base damage, then Weaken subtraction, then Expose addition, then Tank damage reduction. Minimum damage dealt is 0.

---

## Config Panel

A panel, collapsible, visible during play, that edits these live. Changes apply from the next round. Every value below must be editable — these are the open design questions this prototype exists to answer.

**Per class:** HP, Speed, Damage.

**Toggles and values:**
- `TANK_GUARD_ENABLED` — default ON
- `TANK_GUARD_COOLDOWN` — default 0 (usable every round); test 1 and 2
- `TANK_DAMAGE_REDUCTION` — default 3
- `HEALER_CHARGES` — default 6
- `MEND_AMOUNT` — default 12
- `ROGUE_DODGE_CHARGES` — default 5
- `EXPOSE_BONUS` — default 5
- `WEAKEN_REDUCTION` — default 5
- `SILENCE_COOLDOWN` — default 3
- `ESCALATION_ENABLED` — default OFF
- `ESCALATION_START_ROUND` — default 8
- `ESCALATION_PER_ROUND` — default 2 *(when on, all damage increases by this amount each round from the start round)*

A **Reset to defaults** button, and a **Rematch with same teams** button.

---

## Interface

- Both teams visible on one screen, in a horizontal line, facing each other.
- Each character shows: class name, current/max HP as a bar and a number, and any active status effects.
- The Healer shows remaining Mend charges. The Rogue shows remaining dodge charges. Both must be readable without tapping.
- Assigning actions: tap a character, tap an action, tap a target.
- An **undo** before confirming the round. Misclicking during a playtest and being unable to fix it wastes the test.
- **Combat log**, scrollable, plain text, one line per event, showing exact numbers: `Round 3 — Mage attacks Healer for 23 (18 base +5 Expose). Healer 35 → 12.`
- Round counter.

---

## Modes

**Hot-seat** — two players on one device. Player B's assignment screen must not reveal Player A's choices until both are locked.

**Versus Focus Bot** — a single-player mode where the AI opponent always attacks the enemy Healer, then the enemy Mage, then whatever has the lowest HP. It uses Guard on its own Healer when available and Mend when any ally is below half HP.

This bot is not meant to be a good opponent. It exists to test one specific thing: whether "kill the Healer immediately" is an unbeatable strategy. If the bot wins consistently, that design risk is real.

---

## What This Prototype Must Answer

1. Can a Healer survive round one against a team that focuses it? If not, does Tank Guard fix it, and at what cooldown?
2. Can two defensive teams stalemate? Do six Mend charges terminate the match on their own, or is escalation needed?
3. Is the Rogue worth a slot, given it deals no damage? Compare a Rogue team against the same team running a second Fighter.
4. Is the Tank at Speed 2 too slow to be useful?
5. Does a team of four Mages simply win by acting first?
6. How many rounds does a typical match last?

---

## Build Order

1. Data model, damage calculation, and combat log — verifiable in the console before any interface exists.
2. Team select.
3. Board and action assignment.
4. Hot-seat round loop and victory condition.
5. Config panel.
6. Focus Bot.

Stop after step 6. Do not add features not listed in this spec.
