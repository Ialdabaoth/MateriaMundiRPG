# Sheet layouts (draft)

**Status:** agreed in outline (Heph, 2026-11-08; proposal P5 in [PROPOSALS.md](PROPOSALS.md)). This file is the format; the Companion builds it in its 0.5.X line. Details below are a first draft and change as the first two layouts (E9, then OSE) are written.

## The idea

The Companion owns the **surfaces**. A module owns the **layout** that goes on them.

- **The Companion provides** a fixed set of surfaces, a root stylesheet, and the wiring: dice, rolls, the portrait, print.
- **A module provides** a markup layout for each surface, which places values and roll buttons. It also provides the **derivations** that work those values out from the sheet. Any module may ship a layout, but in practice it is the root (`e9-core`, `mm-core`, `ose-core`).

A campaign has one root (WORKFLOWS.md, "Campaign stack"), so a character has one layout: the root's own, or one a later module in the stack overrides.

## 1. Surfaces

The module names its surfaces and gives their sizes (Heph 2026-12-08: the card layout is the module's). A surface is any `layout/<name>.html`; the Companion knows these roles:

| Surface | What prints on it | e9-core's size |
| --- | --- | --- |
| `card-front`, `card-back` | a character's index card (and a creature card's front) | 5 × 3 in |
| `creature-back` | a bestiary creature card's back | 5 × 3 in |
| `page-1` … `page-N` | the letter pages, in order | 8.5 × 11 in |
| an entry card's front and back | one entry each, named in `layout.json` `cards` | mm-core's magic card: 3 × 5 in |
| `paper-1` … `paper-N` | the full character editor drawn live on the record sheet's art (on screen) | the art's size |
| `screen` | the character screen in the Companion (not printed): its panels, their order and what each shows | no size |

Text that doesn't fit is shrunk and, on entry and creature cards, goes on to "(cont.)" cards. On a phone the two card faces are the main view: they sit side by side to swipe, and you tap a value to roll it.

`layout/layout.json` gives each printed surface's size in inches, and the entry cards:

```json
{
  "sizes": { "card-magic": {"width": 3, "height": 5}, "card-magic-back": {"width": 3, "height": 5} },
  "cards": { "magic": {"front": "card-magic", "back": "card-magic-back"} }
}
```

The `screen` surface (Heph 2026-12-09) makes the whole character screen the module's: which panels there are, in what order, with which values and roll buttons. The Companion keeps only its own editors, which the layout places with `<hexmarch-widget>`, plus the name and portrait header and the Manage buttons.

`layout.json` may also give an `"art"` map so a surface borrows another's art and size, e.g. `{"paper-1": "page-1"}`. Art drawn inline has its whites recoloured to `--art-paper` and its blacks to `--art-ink` (Hexmarch #175).

The character's values are named `me.*` in every layout (Hexmarch #174; they were `d.*`). Paper pages also read `me.ab.<id>.id`, `me.tal.<id>.id` and `me.slot.<id>` (id, label, name).

A module that extends another adds to or replaces its sizes and cards by name. A surface with no size doesn't print. `cards.magic` prints one spell, miracle, glamour or dweomer per card; its back, when there is one, prints as the next page so a double-sided print puts it behind its front.

## 2. Files

A module that ships a layout adds these files beside its `module.json`:

```
layout/
  card-front.html
  card-back.html
  page-1.html          (as many pages as it needs)
  layout.css           (optional, scoped; see section 5)
  layout.json          sizes and entry cards (section 1)
derive.json            how named values are worked out (section 4)
```

and names them in its manifest:

```json
{ "layout": "layout/", "derive": "derive.json" }
```

## 3. Markup

A layout file is a fragment of plain HTML using a **whitelist** of elements, plus a few Companion elements. The Companion parses it on load and refuses anything off the list: no scripts, no event attributes, no links out, no images except the portrait slot. Modules come from other authors, so a layout can only arrange; it can't run code.

**Plain elements allowed:** `div span p h1 h2 h3 h4 strong em b i small br hr ul ol li table thead tbody tr th td header footer section`. **Attributes allowed:** `class`, `data-print`, `hexmarch-class` and `hexmarch-title` (below).

**Companion elements:**

| Element | What it does |
| --- | --- |
| `<hexmarch-value key="…">` | Shows a named value (section 4), e.g. `key="stats.name"` or `key="me.ac"`. Optional `format="signed"` shows +1 / −1; `empty="—"` is the text shown when the value is empty. |
| `<hexmarch-roll check="…" key="…" label="…" min="…">text</hexmarch-roll>` | A value you tap to roll. `check` is a check the rules name (`rules.json` `"checks"`, CHARACTER_MODEL.md section 2; e9-core: `ability`, `save`, `skill`, `attack`) with an attribute id in `key`, or one of the Companion's own: `attack` takes its threshold, `damage` rolls the main-hand weapon, `dice` takes an expression. `label` names the roll in the log, `min` is the lowest total. Tap for a plain roll; hold for the rules' roll modifiers (CHARACTER_MODEL.md section 2.1: slide along a spectrum, or pick checkboxes); `damage` and `dice` have none. On paper it prints as plain text. Short for `<hexmarch-do verb="roll">`. |
| `<hexmarch-do verb="…" …>text</hexmarch-do>` | Every layout button is a verb on a target (Heph 2026-12-09). `verb="roll"` takes `<hexmarch-roll>`'s attributes; `verb="prepare"` takes `key` (the preparation level) and `off`, like `<hexmarch-action do="prep">`. `verb="add"` takes `key` and `by`: a whole number, a value (`me.level`, `-me.con`) or dice (`-1d6`, `1d6+{me.con}`), rolled and added, logged under the optional `label`. `verb="set"` takes `key` and `to` (a number or a value). `verb="close"` closes the popup it is in. `verb="pick"` takes `slot` (a rules slot id) and `off`, and opens that slot's picker. `spend` and `refresh` come with resources (CHARACTER_MODEL.md section 4.4). Editable keys so far: `me.hp`, `me.xpNow` (Companion, Hexmarch #173). Scope keys added there: `me.xpNow`, `me.xpNext`, `me.carry.state`, `me.slotLabel.<slot>`, `me.shield`, `levels[].start`. |
| `<hexmarch-field key="…" label="…" focus>` | A number box bound to an editable value (`me.hp`, `me.xpNow`); `focus` puts the cursor in it when its popup opens. |
| `<hexmarch-rich key="…">` | A value drawn as minimal rich text: `#` / `##` headings, `**bold**`, `*italics*`, `__underline__`, `---` line, `[words](https://…)` links (only http, https and mailto open). e9-core's `page-4` prints `me.notes` this way, only when there are notes (Hexmarch #183). |
| `<hexmarch-action do="prep" key="…" off="…">text</hexmarch-action>` | Prepares magic at level `key` straight from a card; `off` names a value that disables it when set. On paper it prints as plain text. Every other tap is a `<hexmarch-go>`. |
| `<hexmarch-go to="…" quick="…" key="…" off="…">text</hexmarch-go>` | A deep link into the screen sheet (Heph 2026-12-09): `to` is a panel name, or `panel.spot` for a `<hexmarch-anchor>` inside it; the screen unfolds that panel and scrolls to it. With `quick`, a tap first opens the small popup surface `quick-<quick>.html` from the same module, with a "Full editor ›" button that goes to `to`. `key` is handed to the popup's widgets (a slot, a preparation level). `off` disables it when set. Names use lowercase words joined by hyphens. |
| `<hexmarch-anchor name="…">` | A spot inside a panel that `<hexmarch-go to="panel.name">` lands on. |
| `<hexmarch-each list="…" as="w">…</hexmarch-each>` | Repeats its contents for each entry of a list, such as weapons, items, prepared magic or followers. Inside, `w.name` and the like are named values. Optional `max="6"` caps the count on a fixed surface; `min="3"` pads with blank entries (`{blank: true}`) for write-in rows. `more` is reserved. |
| `<hexmarch-if key="…">…</hexmarch-if>` | Shows its contents only when the value is set and not zero, false or empty (for example a class with spells). `not` inverts it: `<hexmarch-if key="…" not>`. |
| `<hexmarch-portrait>` | The one portrait slot. |
| `<hexmarch-page-ref ref="…">` | A rules page reference, linked to the wiki like `PageRef.svelte`. |
| `<hexmarch-panel name="…">…</hexmarch-panel>` | A panel on the screen that folds away under its first `<h2>`. The device remembers which panels are open. `name` is one lowercase word and is also the panel's anchor, so the Companion can jump to `magic` or `inventory`. In print it is a plain section. |
| `<hexmarch-widget name="…">` | One of the Companion's own editors, placed by the layout. These are app features, not rules: `effects`, `levelup`, `magic` (preparations), `gear` (inventory, magic items and notes), `retinue` (followers), and for quick popups `prep-picker` (the level from `key`). Status, hands, XP and HP are built from layout pieces in e9-core (screen.html, quick-hp.html, quick-xp.html) since Hexmarch #173. Equipment slots use `<hexmarch-slot>`. The rest get replaced by generic controls bound to rules-defined attributes and resources, slice by slice. |
| `<hexmarch-slot name="…">` | A slot picker for any slot the rules define (rules.json `slots`: hands, armor, crown, amulet, rings, belt, boots…). With no `name` it uses the link's `key`. The sheet stores what is in each slot in `inventory.equipped` (Companion 0.6.92). |

**`data-print`** on any element: `only` means it appears only on paper or PDF, `never` means it appears only on screen.

**`hexmarch-class="cls:key"`** on any element adds the class `cls` while the value `key` is set.

**`hexmarch-title="key"`** on any element shows that value as its tooltip (`a.hint`). Explanations go in tooltips.

**Frame values** the Companion supplies to every layout: `frame.live` (the sheet shows live state, such as current HP, rather than the printed record) and `frame.edit` (the card's editors are wired).

**Example** (a structural sketch, not rules text):

```html
<div class="row">
  <hexmarch-portrait></hexmarch-portrait>
  <div>
    <h2><hexmarch-value key="stats.name"></hexmarch-value></h2>
    <small><hexmarch-value key="me.classLine"></hexmarch-value></small>
  </div>
</div>
<table class="saves">
  <hexmarch-each list="me.saves" as="s">
    <tr><th><hexmarch-value key="s.name"></hexmarch-value></th>
        <td><hexmarch-roll check="save" key="s.id"><hexmarch-value key="s.target"></hexmarch-value></hexmarch-roll></td></tr>
  </hexmarch-each>
</table>
<p data-print="never" class="hint">Tap a value to roll it.</p>
```

## 4. Named values and derivations

A layout can only show values that exist. They come from two places.

1. **The sheet**, by part (CHARACTER_FORMAT.md, version 4): `stats.*`, `gear.*`, `knowledge.*`, `flavor.*`. These are the recorded facts: scores, class, level, XP, items.
2. **The root's derivations**, under `d.*`, worked out from the sheet each time it loads. The sheet stays a record with no derived values (the Companion's sheet/character rule).

`derive.json` is data, not code. It holds **tables** and **formulas** in a small expression language the Companion evaluates:

```json
{
  "format": "hexmarch-derive/1",
  "tables": {
    "abilityMod": { "by": "range", "rows": [ { "min": 3, "max": 3, "value": "…" } ] },
    "saves":      { "by": ["class", "level"], "rows": [ "…" ] }
  },
  "values": {
    "me.strMod":   "lookup(abilityMod, stats.abilities.str)",
    "me.saves":    "lookup(saves, stats.class, stats.level)",
    "me.xpNext":   "lookup(xp, stats.class, stats.level + 1)"
  }
}
```

- **Expressions:** numbers, strings, `null`, named values, `+ - * /`, comparisons, `and or not`, `if(c, a, b)`, `min max floor ceil`, `sum(list, expr)`, `count(list)`, `lookup(table, …keys)`, and `try(expr, fallback)`, which gives the fallback where a lookup finds no row (the last level, say).
- `lookup` returns the matching row; `.column` reads one cell of it (`lookup(ability.str, stats.abilities.str).melee`). `name[expr]` picks the table `name.<value>`, so `progression[stats.class]` is `progression.fighter` for a fighter.
- No loops beyond `sum`/`count`, and no recursion. A value may use other `d.*` values, but a cycle is an error reported on load.
- **Range tables** (`"by": "range"`) find the row whose `min`–`max` holds the key. **Keyed tables** match exact keys. A missing row is an error shown on the sheet, never a silent zero.
- Every table and value comes from the root's licensed source and keeps its page or section reference (`"ref"`), as `rules.json` does today. A layout never introduces numbers of its own.

E9 and MM keep their current engine (`rules.ts`) at first, and the frame exposes its results as `d.*`, so porting their card and page is a pure layout job (Companion 0.5.11, Hexmarch PR #9). OBX (`obx-core`) is the first root that works only through `derive.json`.

## 5. Styling

- The Companion's **root CSS** sets the fonts, sizes, colours (light and dark), and print rules, and gives layouts a small set of classes: `row col grid-2 grid-3 box label value hint small center right`.
- A module's optional `layout.css` is scoped under `.lay-<module>`. Selectors may use classes, `*`, and element names from the whitelist plus `button img label`. It may use `@media print` and `@media (min-width: Npx)`. Not allowed: `@import`, `url()`, positioning outside the surface. Font families are limited to the root's: Georgia, serif, system-ui, sans-serif, monospace.

## 6. Checks on load

When the Companion or Scribe opens a module with a layout, it checks:

- that every element and attribute is on the whitelist
- that every `key`, `list` and `check` resolves for that root and for every sheet, including keys inside an `hexmarch-if`. So a root defines every value it names for every sheet: e9-core's `me.magic` is always an object, with empty strings when there is no magic.
- that every `<hexmarch-go to>` lands on a panel or anchor of the module's `screen` surface, and every `quick` names a `quick-<name>.html` surface
- that `derive.json` has no cycles or missing rows
- that the content fits each fixed surface at default size

Problems show in the module's update/errata report as **needs-decision**, never as a blank sheet.

## Build order

1. **Companion 0.5.X:** the surfaces, root CSS, the markup parser, and `d.*` exposed from today's engine. Then port today's E9 card and page into `e9-core`'s `layout/`, with no visible change.
2. **`derive.json` evaluator**, tested against E9's own numbers.
3. **`ose-core` 0.1.0** ships tables, values and a layout, so OSE gets a character sheet with no new app code.

## Open questions

1. Should a non-root module (a class pack, say) be able to add a block to the root's layout, or only replace a whole surface?
2. Letter pages flow and split automatically, or does the layout place page breaks by hand? For now they flow onto extra pages as sections grow, as today's page does (Companion 0.5.11). Fixed, hand-placed pages would be a later change.
3. Should A4 be offered alongside letter?
