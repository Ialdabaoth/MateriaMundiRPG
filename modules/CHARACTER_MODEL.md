# Character model (draft)

**Status:** agreed in outline (Heph, 2026-12-09; proposal P6 in [PROPOSALS.md](PROPOSALS.md)). This file is the format. Nothing is built yet: the Companion still has E9's abilities, skills, saves and preparation magic in its own code, and moves to this in slices (see "Building it").

## The idea

The Companion has no game in it. It doesn't know what an ability, skill, save, spell level, circle, rarity or Vancian casting is (Heph 2026-12-09: "'spell levels' or circles or item rarities or even vancian casting itself are all rules within a game that Companion might serve to players"; "the character sheet itself shouldnt have abilities or skills or saves hardcoded"). A rules module gives it all of that, with five building blocks:

1. **Attributes**: what a character has, in groups the rules name (E9's six abilities, its skills, its saves; Cairn's three; Fate's skill ladder).
2. **Checks**: how a roll on an attribute works (roll over, roll under, dice pools, Fate dice).
3. **Creation**: making a character is a chain of **procedures** (EVENTS_FORMAT.md): roll an origin, roll or buy or assign abilities, pick a class. So 3d6-in-order, point-buy, a standard array, or Cairn's or Into the Odd's short lists are all just different procedures.
4. **Resources**: ranks, lists and pools, for magic and anything else that gets used up.
5. **Layout**: sheet layouts (SHEET_LAYOUT.md) lay out the rules' groups by iterating them, so one layout serves six abilities or three.

**Names.** Every key, id and verb in this format is a single lowercase token, with no spaces (Heph 2026-12-09: a third-party generator's parser might trip on spaces): `prepare`, `spellbook`, `str`. What a player reads ("Prepare a spell", "Strength") is always a separate label the rules give.

## 1. Attributes

`rules.json` `"attributes"` lists groups, in the order a sheet shows them:

```json
"attributes": [
  {"group": "abilities", "label": "Abilities", "type": "score", "range": [3, 18], "items": [
    {"id": "str", "label": "Strength", "short": "Str"},
    {"id": "dex", "label": "Dexterity", "short": "Dex"}
  ]},
  {"group": "saves", "label": "Saves", "type": "target", "derived": true, "items": [
    {"id": "death", "label": "Death", "hint": "disease or poison"}
  ]},
  {"group": "skills", "label": "Skills", "type": "target", "derived": true, "items": [
    {"id": "stealth", "label": "Stealth", "hint": "Move silently, hide, ambush"}
  ]},
  {"group": "vitals", "label": "Hit points", "type": "track", "items": [{"id": "hp", "label": "HP"}]}
]
```

- `type`: what kind of value it is, which decides the editor and how it prints:
  - `score`: a number in `range`;
  - `target`: a number a check is rolled against;
  - `track`: a current value against a maximum (HP, which works like a `counter` pool, section 4);
  - `rung`: a place on a named ladder (Fate's "Good (+3)"), with the ladder in `ladder`;
  - `text`, `choice` (from `options`), `flag`.
- `derived: true`: worked out by a formula, never recorded (Heph 2026-12-09: "some attributes will need to be derived formulas"). Formulas use `derive.json`'s expression language (SHEET_LAYOUT.md section 4), where `me` is the character (`me.level`, `me.class`, and every attribute by id, `me.con`) and `this` is the attribute being worked out (Heph 2026-12-09). A formula sits on the item itself (E9's Death save, `"formula": "15 - (me.level + me.con)"`), on its group to cover every item (`"formula": "clamp(15 - (me.level + me[this.ability]), 5, 20)"`, where `this.ability` is the item's own field), or in `derive.json` when it needs tables (OSE: `"formula": "lookup(saves, me.class, me.level, 'death')"`; `lookup` takes any number of keys, and function names ignore case). A formula may use any attribute, recorded or derived; a cycle is an error shown on load, and so is an unknown name or a missing table row (never a silent zero).
- Only recorded values are saved on the sheet.
- Any other field on an item (`ability`, `save`, `hint`) is the module's own, readable by its `derive.json` and layouts. Today's `abilities`, `skills` and `scores` blocks in e9-core become `attributes` groups and `derive.json` tables.

## 2. Checks

`rules.json` `"checks"` says how each kind of roll works:

```json
"checks": {
  "save":  {"label": "Save",  "dice": "d20", "against": "target", "pass": "atleast"},
  "skill": {"label": "Skill", "dice": "d20", "against": "target", "pass": "atleast"},
  "stat":  {"label": "Save",  "dice": "d20", "against": "value",  "pass": "atmost"},
  "fate":  {"label": "Roll",  "dice": "4dF", "add": "value",      "vs": "difficulty"}
}
```

- `dice`: any dice expression, including `dF` (Fate) and pools (`"pool": "value", "dice": "d6", "count": "atleast:5"`).
- `against` / `add` / `pass`: roll over a target, roll under the value, add the value and beat a difficulty, or count successes.
- Each attribute group (or item) names its `check`. A layout's `<hexmarch-roll check="…">` takes these ids, in place of the Companion's built-in `talent` and `save`.
- Roll modifiers are the module's (section 2.1). A check may also name a procedure to run instead (`"run": "e9-check"`) when the plain forms aren't enough.

The E9 numbers stay exactly as they are; only where they live changes. (The values above are a shape sketch, not E9's rules.)

### 2.1 Roll modifiers

Tapping a roll button rolls it plain. Holding it offers what the rules say (Heph 2026-12-09). The app knows only those two gestures; every choice, its name and what it does come from `rules.json` `"modifiers"`, which a check can override field by field with its own `"modifiers"`.

- **`"hold": "slide"`** offers one step of a **spectrum**: an ordered scale from worst to best with the plain roll in the middle. Better steps show above the button and worse ones below; slide onto one and let go. Slide only ever gives a spectrum.
- **`"hold": "pick"`** opens a panel of **checkboxes** (`"picks"`) ticked together, then Roll. Several situational modifiers at once, e.g. OSE +2 cover and −1 light.

A step or a pick may `add` a number. A pick may also move `step` places along the spectrum (+ toward the best end), so opposite picks cancel and a run holds at either end (E9: easy and hard cancel). A step changes the dice only through the check's own `"spectrum"`, which maps step ids to dice; a step it doesn't name rolls the check's plain `dice`.

```json
"modifiers": {"hold": "slide", "spectrum": [{"id": "hard", "label": "Hard"}, {"id": "normal", "label": "Normal"}, {"id": "easy", "label": "Easy"}]},
"checks": {"save": {"dice": "d20", "against": "target", "pass": "atleast", "spectrum": {"easy": "2d20kh1", "hard": "2d20kl1"}}}
```

Other games, as a check: 5E `[disadvantage, normal, advantage]` with `2d20kl1`/`2d20kh1`; a ±N scale as steps that only `add`; OSE `"hold": "pick"` with `{"id": "cover", "label": "Cover", "add": 2}`. Rules that set a step themselves (E9 follower loyalty in `attitudes.direct`, terrain grades) name a step id, and a circumstance the player holds is combined with it along the same spectrum. Roll modifiers are the options of the `roll` verb (section 4.4); `<hexmarch-do verb="roll">` and its short form `<hexmarch-roll>` take them.

## 3. Creation

`rules.json` `"creation"` is the chain of procedures that makes a character, in order:

```json
"creation": [
  {"step": "origin", "label": "Origin", "run": "origin"},
  {"step": "abilities", "label": "Abilities", "run": "abilities-3d6"},
  {"step": "class", "label": "Class", "run": "pick-class"},
  {"step": "gear", "label": "Gear", "run": "starting-gear"},
  {"step": "name", "label": "Name", "run": "name"}
]
```

Each `run` is a procedure in the module's `procedures/` (Materia Mundi's origin roll already is one, MMRPG #196). A step can offer alternatives for the player or referee to pick, and the campaign can set the default:

```json
{"step": "abilities", "label": "Abilities", "options": [
  {"run": "abilities-3d6", "label": "3d6 in order"},
  {"run": "abilities-pointbuy", "label": "Point buy"},
  {"run": "abilities-array", "label": "Standard array"}
]}
```

Procedures write the character with a new effect, `set` (`{"effect": "set", "attribute": "str", "value": "{r}"}`), and need three player-facing step types the runner gains:

- `pick`: choose one or more from a list (a class, a subtype; today's troll `choose`).
- `assign`: place a list of values onto a group's attributes (a standard array; 4d6-drop-lowest then arrange).
- `spend`: share out a budget with a cost table (point buy; a Fate skill pyramid with "no more at a rung than the rung below").

Cairn is then three `score` attributes, an `abilities` procedure rolling 3d6 for each, and a `hp` track rolled with 1d6. Into the Odd is the same with different labels. Fate is a `rung` group with a `spend` step.

## 4. Resources

### 4.1 Ranks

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

### 4.2 Lists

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

### 4.3 Pools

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

### 4.4 Verbs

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

### 4.5 Modifiers

What changes a pool is written in the effects language magic items already use (equipment `magic[].effects`), with two new targets:

```json
{"pool": "prepared", "less": [1, 1], "if": "me.slots.armor and me.slots.armor.type == 'light'"}
{"block": "prepared", "if": "me.slots.armor and has(['medium', 'heavy'], me.slots.armor.type) or me.slots.off and me.slots.off.shield", "by": "if(me.slots.off and me.slots.off.shield, me.slots.off.name, me.slots.armor.name)"}
```

- `if`: a formula over `me` (it can read `me.slots.<id>`, false when empty, and `me.pools.<id>`); the effect applies while it is true.
- `less`: slots taken off each rank (or a number off a counter's `max`).
- `block`: the pool can't be spent while the condition holds; the Companion says why, naming the cause from the optional `by` formula (Companion 0.6.95).

This replaces the wizard's `magic.armor` block.

### 4.6 On the sheet

A character keeps what it holds under `resources`, keyed by list and pool id:

```json
"resources": {
  "spellbook": [{"ref": "mm:fireball", "name": "Fireball", "circle": 3}],
  "prepared": [{"ref": "mm:fireball", "circle": 3, "spent": false}],
  "points": {"used": 2}
}
```

An entry keeps its rank under the rank's own `field`, and only when the catalog leaves it open (as sheets do today). Per HONEST TABLE (no migration shims until 0.8.X), sheets move from `inventory.book` / `inventory.prepared` to this once, when the first slice lands.

### 4.7 What the Companion shows

The Companion draws generic panels, one per list and pool, in the order the class gives them, under a tab the rules name (`"resources": {"tab": "Magic"}`). Labels, rank names, badges and button names all come from the rules. It still owns the parts that aren't rules: the layout of a panel, dice, rolling, saving, and checking that a `prepare` fits (the slot-fitting it already does, rank by rank).

A class with no `resources` shows no tab.

### 4.8 E9 and Materia Mundi, worked through

| Class | Lists | Pools | Modifiers |
| --- | --- | --- | --- |
| Wizard (e9-core) | `spellbook` (arcane, rank circle) | `prepared`: slots by circle from `spellbook`, `holds: lower`, refresh `rest` | light armor `less: [1, 1]`; medium, heavy, shield `block` |
| Priest (e9-core) | `prayerbook` (divine) | `prepared` ("Prayer strips"), same table | |
| Druid (mm-core) | `glamours` (primal; `size` = a known limit, if the rules give one) | `prepared` ("Talismans") | |
| Dweomersmith (mm-core) | `craftbook` (dweomer, rank circle, derived from rarity) | `prepared` ("Dweomers"); circle 1 slots recharge an item (a procedure) | |
| Any class (example) | | `luck`: counter, refresh `session` | |

mm-core's ranks layer over e9-core's as other rules.json blocks do (`extends`): it adds `rarity` and the dweomer `derive` table.

### 4.9 Other games, as a check

- **OSE / B/X**: rank `level` 1-6; `spellbook`; `prepared` slots with `holds: same`, refresh `rest`. Clerics have no list `from`: their `prepared` takes any divine entry (`holds` filter on the pool).
- **Spell points**: a `counter` with `cost` by rank.
- **Shadowdark**: a `free` pool of known spells plus a `cast` procedure: roll, and on a failure the procedure blocks that spell until `rest`.
- **5E**: `prepared` list (`size` by level) plus `slots` with no `from` that any prepared spell `spend`s, and `free` cantrips.

## 5. Layout

Sheet layouts (SHEET_LAYOUT.md) gain two things, so a layout follows the rules' groups instead of naming E9's:

- `<hexmarch-each group="abilities" as="a">` repeats for each attribute in a group, with `a.label`, `a.short`, `a.value`, and `a.check` for a `<hexmarch-roll check="{a.check}" key="{a.id}">`. Pools and lists work the same way (`<hexmarch-each pool="prepared" as="s">`).
- The root's base layout uses only these, so a module that changes the abilities (or a simpler root) needs no new layout. A layout that places a particular attribute by id still works; checks on load warn if it names one the rules don't have.

## 6. On the sheet

A character records only what was rolled, picked or written: attribute values whose `derived` is not set, under `attributes` by id; resources under `resources` (section 4.6); and the creation choices (`creation: {"abilities": "abilities-pointbuy"}`), so a level-up or a reroll knows how the character was made. Everything else is derived on load. Per HONEST TABLE (no migration shims until 0.8.X), sheets move to this once, slice by slice.

## Building it

In slices, each keeping today's sheets and screens working until it lands:

1. **Attributes and checks**: e9-core's `abilities`, `skills`, `scores` and saves become `attributes` groups, `checks` and `derive.json`; the Companion's sheet, roller and layouts read them. The guard test gains ability, skill and save words.
2. **Creation**: the runner's `set`, `pick`, `assign`, `spend`; e9-core's and mm-core's ability roll, origin and class pick as procedures; the Builder walks `creation`.
3. **Ranks**: `ranks` in e9-core and mm-core (the dweomer `derive` table moves from `magic.systems[].circles`); rank names and badges from the rules; the guard test gains `circle` and `rarity`.
4. **Lists and slots**: class `resources`; the Magic tab draws from them; `magic.slots`, `book`, `prepared` go.
5. **Modifiers**: armor as effects; `magic.armor` goes.
6. **Counters, free pools, events**: HP as a track, a `rest` button, the first non-magic pool.

A second root (OBX) written only in this format is the test that nothing E9 is left in the app. Module changes go to the module threads (E9 0.1.X for e9-core, MM 0.2.X for mm-core); app changes and the procedure runner's new steps to the Companion thread.
