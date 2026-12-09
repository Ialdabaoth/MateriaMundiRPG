# Resources (draft)

**Status:** agreed in outline (Heph, 2026-12-09; proposal P6 in [PROPOSALS.md](PROPOSALS.md)). This file is the format. Nothing is built yet: the Companion's Magic tab still runs on the old class `magic` block until the first slice lands (see "Building it" below).

## The idea

The Companion has no notion of spell levels, circles, item rarities, or Vancian casting of its own (Heph 2026-12-09: "'spell levels' or circles or item rarities or even vancian casting itself are all rules within a game that Companion might serve to players"). It knows four neutral building blocks, and a rules module wires them up:

1. **Ranks**: named, ordered scales an entry sits on (E9's circles, Materia Mundi's rarities).
2. **Lists**: collections a character keeps (a spellbook, known glamours).
3. **Pools**: things that get used up and come back (preparation slots, spell points, feats per day, ammunition).
4. **Verbs**: three built-in actions on pools, `prepare`, `spend` and `refresh`, plus module **procedures** (EVENTS_FORMAT.md) for anything stranger.

E9's preparation magic becomes e9-core's setup of these blocks, and another root (OSE, ACKS, Shadowdark) sets up its own. Resources are not only magic: a pool can hold fighter feats, luck, hit dice or arrows.

**Names.** Every key, id and verb in this format is a single lowercase token, with no spaces (Heph 2026-12-09: a third-party generator's parser might trip on spaces): `prepare`, `spellbook`, `circle`. What a player reads ("Prepare a spell", "Spellbook") is always a separate label the rules give.

## 1. Ranks

`rules.json` `"ranks"` declares each scale once:

```json
"ranks": {
  "circle": {
    "field": "circle",
    "values": [1, 2, 3, 4, 5],
    "names": ["1st circle", "2nd circle", "3rd circle", "4th circle", "5th circle"],
    "short": ["1st", "2nd", "3rd", "4th", "5th"]
  },
  "rarity": {
    "field": "rarity",
    "values": ["common", "uncommon", "rare", "legendary"],
    "names": ["Common", "Uncommon", "Rare", "Legendary"],
    "short": ["C", "U", "R", "L"]
  }
}
```

- `field`: the entry field the rank is read from (equipment `magic[].circle`). An entry may list several (`rarities`, the plural of `field`) when it can be made at more than one.
- `values`: the scale, lowest first. Order is all the app knows: "lower" means earlier in this list.
- `names`, `short`: what the player reads, in full and on a badge or printed card.

**Derived ranks.** A rank can be worked out from another through a table, for entries that don't carry it. Materia Mundi's dweomers take their circle from their rarity and form (2E pp. 16 and 51):

```json
"circle": {
  "field": "circle",
  "derive": [
    {"system": "dweomer", "from": "rarity", "forms": ["potion"], "map": {"common": 1, "uncommon": 2, "rare": 3}},
    {"system": "dweomer", "from": "rarity", "except": ["potion"], "map": {"common": 2, "uncommon": 3, "rare": 4, "legendary": 5}}
  ]
}
```

The first `derive` entry whose `system`, `forms` and `except` match wins. A value the map leaves out (a legendary potion) has no circle, so it can't be prepared, though it is still a legendary item. This replaces `magic.systems[].circles` (MMRPG #209), which moves here unchanged in meaning.

## 2. Lists

A class's `"resources"` block names its lists:

```json
"resources": {
  "lists": [
    {"id": "spellbook", "label": "Spellbook", "holds": {"system": "arcane"}, "rank": "circle"}
  ]
}
```

- `holds`: what may go in it, as a filter on catalog entries (`system`, `tags`, `form`). Free text the player writes is always allowed too.
- `rank`: the scale its entries are sorted and labelled by.
- `size` (optional): how many it may hold at each level, from level 1; `null` means any number. The druid's "known glamours" limit is a list `size`.
- `max` (optional): the highest rank it may hold at each level.

## 3. Pools

A pool is something that gets used up. There are three kinds:

**`slots`**: so many slots of each rank, by level. Each slot holds one entry from a list, and is spent when used. E9 preparation:

```json
{"id": "prepared", "label": "Prepared spells", "kind": "slots", "rank": "circle", "from": "spellbook",
 "table": [[1], [2], [2, 1], [2, 2], [2, 2, 1], [2, 2, 2], [0, 3, 2, 1], [0, 2, 2, 2], [0, 0, 3, 2, 1]],
 "holds": "lower", "refresh": "rest"}
```

- `table`: one row per level, from level 1; each row gives the slots of each rank value in order.
- `holds`: `"lower"` = a slot may hold an entry of its rank or any lower one (E9); `"same"` = only its own rank (OSE-style spell levels).
- `from`: the list it is prepared from; leave it out for a pool that holds nothing (feats per day).

**`counter`**: a number that goes down and comes back. Spell points, luck, ammunition:

```json
{"id": "points", "label": "Spell points", "kind": "counter", "max": [4, 6, 9], "cost": {"rank": "circle", "map": {"1": 1, "2": 2, "3": 3}}, "refresh": "rest"}
```

- `max`: by level, from level 1 (or a number).
- `cost`: what spending an entry costs, by its rank. Leave it out and each `spend` costs 1.

**`free`**: no limit (cantrips, at-will powers). It is listed so the app can show and roll its entries.

Every pool has `label`, and `refresh`: the name of the event that brings it back (`rest`, `day`, `session`). The rules name their own events; the Companion shows each as a button labelled by the rules (`"events": {"rest": "Rest"}`), and an Atlas procedure can fire one for a party (`{"refresh": "rest"}`).

## 4. Verbs

The app runs three verbs on pools, and nothing else:

| Verb | On `slots` | On `counter` | On `free` |
| --- | --- | --- | --- |
| `prepare` | put an entry from `from` into a free slot that can hold it | | |
| `spend` | mark that slot spent | take its `cost` off | nothing to take; it is just used |
| `refresh` | unspend every slot | back to `max` | |

Anything else is a **procedure** in the module (EVENTS_FORMAT.md), run by the same runner as the Atlas's: a casting roll, a miscast table, a recharge that rolls. A pool or a list entry names it:

```json
{"id": "cast", "label": "Cast", "pool": "prepared", "verb": "spend", "then": "casting-roll"}
```

The procedure gets the entry, the character and the pool, and may `spend`, `refresh` or block.

## 5. Modifiers

What changes a pool is written in the effects language magic items already use (equipment `magic[].effects`), with two new targets:

```json
{"pool": "prepared", "less": [1, 1], "when": {"armor": ["light"]}}
{"block": "prepared", "when": {"armor": ["medium", "heavy", "shield"]}}
```

- `less`: slots taken off each rank (or a number off a counter's `max`).
- `block`: the pool can't be spent while the condition holds; the Companion says why.

This replaces the wizard's `magic.armor` block.

## 6. On the sheet

A character keeps what it holds under `resources`, keyed by list and pool id:

```json
"resources": {
  "spellbook": [{"ref": "mm:fireball", "name": "Fireball", "circle": 3}],
  "prepared": [{"ref": "mm:fireball", "circle": 3, "spent": false}],
  "points": {"used": 2}
}
```

An entry keeps its rank under the rank's own `field`, and only when the catalog leaves it open (as sheets do today). Per HONEST TABLE (no migration shims until 0.8.X), sheets move from `inventory.book` / `inventory.prepared` to this once, when the first slice lands.

## 7. What the Companion shows

The Companion draws generic panels, one per list and pool, in the order the class gives them, under a tab the rules name (`"resources": {"tab": "Magic"}`). Labels, rank names, badges and button names all come from the rules. It still owns the parts that aren't rules: the layout of a panel, dice, rolling, saving, and checking that a `prepare` fits (the slot-fitting it already does, rank by rank).

A class with no `resources` shows no tab.

## 8. E9 and Materia Mundi, worked through

| Class | Lists | Pools | Modifiers |
| --- | --- | --- | --- |
| Wizard (e9-core) | `spellbook` (arcane, rank circle) | `prepared`: slots by circle from `spellbook`, `holds: lower`, refresh `rest` | light armor `less: [1, 1]`; medium, heavy, shield `block` |
| Priest (e9-core) | `prayerbook` (divine) | `prepared` ("Prayer strips"), same table | |
| Druid (mm-core) | `glamours` (primal; `size` = a known limit, if the rules give one) | `prepared` ("Talismans") | |
| Dweomersmith (mm-core) | `craftbook` (dweomer, rank circle, derived from rarity) | `prepared` ("Dweomers"); circle 1 slots recharge an item (a procedure) | |
| Any class (example) | | `luck`: counter, refresh `session` | |

mm-core's ranks layer over e9-core's as other rules.json blocks do (`extends`): it adds `rarity` and the dweomer `derive` table.

## 9. Other games, as a check

- **OSE / B/X**: rank `level` 1-6; `spellbook`; `prepared` slots with `holds: same`, refresh `rest`. Clerics have no list `from`: their `prepared` takes any divine entry (`holds` filter on the pool).
- **Spell points**: a `counter` with `cost` by rank.
- **Shadowdark**: a `free` pool of known spells plus a `cast` procedure: roll, and on a failure the procedure blocks that spell until `rest`.
- **5E**: `prepared` list (`size` by level) plus `slots` with no `from` that any prepared spell `spend`s, and `free` cantrips.

## Building it

In slices, each keeping today's sheets and screens working:

1. **Ranks**: `rules.json` `ranks` in e9-core and mm-core (the dweomer `derive` table moves from `magic.systems[].circles`); the Companion reads rank names, order and badges from them, and the hard-coded rarity list, "1st/2nd" wording and `circleWord` go. The guard test (`no-hardcoded-rules.test.ts`) gains `circle` and `rarity`.
2. **Lists and slots**: class `resources` in e9-core and mm-core; the Magic tab draws from them; `magic.slots`, `book`, `prepared` go; sheets move to `resources`.
3. **Modifiers**: armor as effects; `magic.armor` goes.
4. **Counters, free pools, events and procedures**: the first non-magic pool and a `rest` button; procedures for odd cases when a game needs one.

Module changes go to the module threads (E9 0.1.X for e9-core, MM 0.2.X for mm-core); app changes to the Companion thread.
