# Materia Mundi core module (mm-core): changelog

The Materia Mundi rules as data, from the Materia Mundi Compendium (canon source). The version lives in `module.json`. Every merged PR bumps the patch; each sprint bumps the minor.

Options are parts of the module a campaign can switch on. `e9` (Materia Mundi for E9, ruleset id `e9mm`) plays the setting on E9 rules, with MM origins as race-as-class, and needs `e9-core`.

## 0.2.0 (draft, in progress)

- Second edition. Materia Mundi 2E is rebuilt on the E9 core rules, so mm-core now `requires` and `extends` e9-core (2E): mechanics, saves (Death), the twelve skills, Fighter, Expert, Wizard and Priest come from e9-core. One ruleset, `mm` (Heph 2026-12-07); the `e9` option (`e9mm`) retires and `e9/` goes once the Companion stops importing it.
- `rules.json` holds only what MM adds (2E Compendium pp. 12-16): humans may take any class; dwarf (fighter + dweomersmith), elf (fighter + expert + druid), gnome (expert + druid) and beastfolk in two kinds (fighter + druid, or expert + druid as `beastfolk-wise`), with Stonesense, Acute Senses, Small Size and Animal Form; the multi-class rule; the origin roll (1-4 human, 5 dwarf, 6 fey: 1-3 elf, 4-5 gnome, 6 beastfolk); the Druid and Dweomersmith magic-user types.
- No longer `private`.
- `equipment.json` magic lists rebuilt from the 2E text: 51 arcane spells (pp. 99-108; Floating Disc is now Floating Hand, Read Thoughts is Hear Thoughts, Detect Illusions is Thoughtshield, Shelter is Sheltering Dome, and Elemental Wall is four spells, Wall of Stone, Ice, Miasma and Flame), 56 divine miracles (pp. 113-118; the Artifice domain's Enchant ... Dweomer miracles are now Common, Uncommon and Rare Dweomercraft) and 40 primal glamours (pp. 121-129; Stone, Water, Air, Flame and Wood have four each, Dream, Wyrd, Beast and Bardsongs five each; Leyline Travel is gone and Nature's Ally is new). Each summary is the first sentence of the 2E entry. Saves are `save:death`, and the bestiary's save key is `death`.
- Still to convert from the 2E text: `equipment.json` gear (panoply, alchemy, magic items, golem armor) and the dweomer list, and `bestiary.json`.

## 0.1.0

- Materia Mundi becomes its own module. `rules.json` (origins, classes, origin roll tables, mechanics; was the Companion's `src/rules/options/mm-options.json`), `equipment.json` (Compendium arms, armour, gear and magic lists; was `src/equipment/mm-equipment.json`) and `bestiary.json` (was `src/bestiary/mm-bestiary.json`) move here unchanged.
- MM-for-E9 becomes the module's `e9` option: `e9/rules.json` (was `src/rules/options/e9mm-options.json`) and `e9/equipment.json` (was `src/equipment/e9mm-equipment.json`), unchanged.
- The Companion still bundles these files at build time; ruleset ids (`mm`, `e9mm`) and every equipment and creature id are unchanged, so saved characters are unaffected.
