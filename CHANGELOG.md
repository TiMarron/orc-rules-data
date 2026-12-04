# Changelog

Notable changes to the data and its schema. Versioning is described in the
README: patch for text fixes, minor for new records and optional fields,
major for renamed or removed ids, new required fields and markup changes.

## 0.18.0 — 2026-12-04

### Added

- Three record types and a creature field, for GM Core's Building Creatures and
  Monster Core's creature chapters: `family` (a group of creatures, with its
  printed membership, transformations, rules and advice, and no lore), the
  optional `family` on a creature record, `adjustment` (a printed
  transformation of a creature — Elite and Weak, ghosts, ghouls, liches,
  vampires, werecreatures and the rest — as operations plus printed caveats)
  and `scale` (the eleven creature-building tables, by level −1…24).
- Records: GM Core's creature-building tables, Monster Core's creature
  families and the adjustments they print; creatures carry their family.
- Validator checks: family membership compared in both directions, a family's
  parent, adjustment references to scales' tiers, abilities removed or
  substituted per targeted creature, a `requires` naming an adjustment, scale
  levels without gaps and cells under a carried tier.
- A level value's `part` (`dc` or `attack`), which a reference into the Spell
  DC table's two-number cells must name; the Area Damage table's `unlimited`
  and `limited` tiers; a die floor beside a repeating die ("minimum 1d6").
- Validator checks: an ability an adjustment replaces, and one an option entry
  removes or replaces, exists on every targeted creature; a dragon age's spell
  block is keyed by a creature the adjustment applies to; a creature's `family`
  names a family.

## 0.17.0 — 2026-11-23

### Added

- `byDegree` on a spell's damage part: what the book prints for each degree of
  success, as a share of the damage, in place of the basic-save or attack scale.
- `to` on a spell's damage part: only the living or only the undead take the
  damage.
- `asMaterial` on a spell's damage part: the damage counts as silver or cold
  iron.
- `against` on a spell's modifier part: the trait of the effects the modifier
  applies against.
- `who` on a spell's tempHp part: the caster gains the Hit Points.
- `upTo` on a spell's push part: the book prints "up to" the distance.
- `hours` in a spell's `duration`, and `hours` on a temporaryImmunity part.
- The spell part kinds `restriction` (cannot use reactions or actions for a
  time) and `fastHealing`.
- `projectiles` on a spell's effect block and on its variants: the number of
  projectiles for each action spent casting. Beside it `targets` is per
  projectile.

### Data

- Spell effect blocks now cover ranks 3–10 for the first time: 63 blocks
  (rank 3: 18, rank 4: 14, rank 5: 11, rank 6: 5, rank 7: 5, rank 8: 5, rank 9:
  4, rank 10: 1), 8 of them `whole: true` (rank 3: 6, rank 4: 1, rank 6: 1).
  Ranks 1–2 (cantrips included) hold 98 blocks, 46 of them `whole: true`.
- 14 more rank 1–2 spells are `whole: true` than in 0.16.0 (46 against 32): 15
  gained the mark, one (protection) lost it.

## 0.16.0 — 2026-11-20

### Added

- The `table` record type, for the tables a GM reads a number from, and three
  of GM Core's: DCs by Level (with its Spell Rank column), DC Adjustments (with
  the rarity each adjustment stands for) and Simple DCs.
- `identifiedBy` on a trait record: the skills GM Core's Creature Identification
  Skills table prints for a creature with the trait. The 21 traits the table
  lists carry it.

## 0.15.0 — 2026-11-14

### Added

- NPC Core (`npc-core`) as a source book. Its first records: 264 creatures,
  the firearm traits capacity, concussive, kickback and scatter, the troop trait
  and the Troop Defenses and Troop Movement abilities, four spells and 39 items (the musket staves and the malefic mirror, the firearms and their ammunition, the machete, frying pan and war razor; the maps, fetters, surprise dolls and oils of sympathy with their variants).
  The NPCs the book names for a deity or an organization of the setting carry a
  generic name instead (Pilgrim of Self-Perfection, Order Knight Cavalry Brigade).

## 0.14.0 — 2026-11-10

### Added

- `speed:land` as the `stat` of a spell's modifier part: the land Speed only.

### Changed

- Fleet Step, Tailwind and Athletic Rush modify `speed:land`, as their bare
  "Speed" reads (Player Core p.420). `speed` now means all of a creature's
  Speeds, as the five records that keep it print.

## 0.13.0 — 2026-11-07

### Added

- `climb` on feats and heritages: `notOffGuard`, `successIsCritical`.
- `fall` on feats and heritages, exactly one of: `shorter` (skill and feet by
  rank, `legendaryNoDamage`), `noDamage` (with `freeHand` when the text asks for
  one), `halfDistance`.
- `effect.pit` on a hazard's ability: `side` and `depth` in feet.
- Eleven records carry the new fields, read from the book: Combat Climber, Sure
  Feet, Cliffscale Lizardfolk, Deep Orc, Vine Leshy and Shortshanks Hobgoblin
  (`climb`);
  Cat Fall, Skyborn Tengu, Leaf Leshy, Windweb Tripkee and Unbreakable Goblin
  (`fall`). The hidden pit carries its measure, 10 feet square and 20 feet deep,
  with `whole: true`. All twelve are `"assistant"`, with a review note naming the
  page. Every other part of these records' effects stays in the text.

## 0.12.0 — 2026-10-25

### Added

- `spell.effect`: what a spell does as structured parts (damage, condition,
  push, heal, temporary Hit Points, modifier, weakness, resistance, temporary
  immunity), with the degrees each applies on, how it heightens, the range,
  area, targets and duration as structure, a version per action count, and
  `whole`: whether the text adds a rule beyond the structure. A heightened
  entry may carry a full `effect` that replaces the block from its rank up.
  A duration is a number of rounds or minutes, sustained, permanent, or the
  start or end of the caster's or the target's next turn — among them
  `untilEndOfCasterNextTurn`, "until the end of your next turn".
- 95 records among the cantrips and spells of ranks 1–2 carry an `effect`, 32
  of them `whole: true`. All 95 are `"assistant"`: every number was checked
  against the book. 88 carry the review note "effect read from the book p.N";
  the other 7 keep an earlier review note (4) or the note on their corrected
  defense (3).

### Changed

- Three records' `defense` is now basic, as the text prints: daze, brain drain
  and floating flame.

### Without an effect

The other 181 cantrips and spells of ranks 1–2 are read and named, and carry no
`effect` because the vocabulary has no word for what they do. Ranks 3 and above
are not yet classified; they follow in later waves.

- utility, 83: a bonus, a penalty, a roll made twice, extra healing or damage by
  a formula, an attitude, a compulsion, and other effects that fit no part.
- object, 20: the spell acts on an item, food or a weapon, not on a creature.
- hours, 16: its effect lasts hours or is worked out of encounter time.
- illusion, 13: a sensory effect that is no rule the parts can state.
- summon, 11: a creature appears; its stat block is the effect.
- polymorph, 10: the target takes a new form, whose statistics are the effect.
- movement, 9: a Speed, a fall slowed, or a creature moved.
- terrain, 9: a zone that lasts and changes what crosses it.
- companion, 5: the spell acts on the caster's companion or minion.
- counteract, 4: the spell is a counteract check against another effect.
- affliction, 1: it cleanses an affliction.

## 0.11.0 — 2026-10-23

### Added

- `light`: the light a record sheds — bright and dim radius, shape, how long
  it lasts, its fuel, whether it can be closed — or the record whose light it
  sheds (`as`). 33 records: the torch, candle, hooded and bull's-eye lanterns
  and glow rod; the magic items that shed light (everlight crystal, holy chain, life-saver mail,
  searing blade, shining ammunition, shining symbol, staff of illumination,
  each grade a record of its own); the light, everlight, angelic wings, vital
  luminance, reaper's lantern, touch of the moon and life-giving form spells;
  Halo; the oracle's flames curse; the sacred glow gift; and seven creatures
  whose abilities shed light. The text prints a dim radius only where it does;
  elsewhere the book's rule — dim light to double the bright radius — applies.
- `darkness`: an area of darkness a record makes — radius, shape, what it turns
  light into, how it treats magical light, whether light passes through it.
  The darkness spell (and its 4th-rank heightening, which darkvision sees
  through only as concealed), cloak of shadow, and the caligni skulker's death.
- 15 of these records gained a review note (`editNote`), and all 36 are now
  `"assistant"`: their numbers were checked against the book.

### Without a light field

- The plain lantern: the book prints a shared Lantern paragraph with no radius,
  and its price table lists only the bull's-eye and hooded lanterns.
- The peering aeon stone sheds dim light only while in bright light, so it
  changes no light level. The wands of hopeless night cast `darkness`, whose
  record carries the field; the explorer's yurt keeps light in, it sheds none.
- Light effects that light no area (dazzling flash, moonbeam, revealing light,
  spray of stars, holy light, sunburst, the brilliant runes) and glows with no
  radius (oil of revelation, the cosmos oracle, the dragonblood heritage).

## 0.10.0 — 2026-10-20

### Added

- A subclass may name the `keyAttribute` it lets the character choose besides
  the class's own. The ruffian's Strength, the scoundrel's Charisma and the
  mastermind's Intelligence; the thief offers none, and the rogue's own key
  attribute stays Dexterity.

### Fixed

- The ruffian's text as the book prints it: "whatever tools you have", without
  "at hand", and a paragraph break after its opening paragraph.
- The scoundrel's text: a period after "diplomat", and "key attribute" where
  the source had the legacy "key ability score".
- The thief's text: no "especially if you can do so completely unnoticed",
  and "testing your clients' vaults".

## 0.9.0 — 2026-10-16

### Changed — breaking

- Arcane schools and theses are `subclass` records: `school.*` and `thesis.*`
  ids became `subclass.wizard-*` (`school.school-of-mentalism` is now
  `subclass.wizard-school-of-mentalism`), a school's `curriculum` is
  `grantedSpells` and its `schoolSpells` are `focusSpells`. The `school` and
  `thesis` types, their schemas and folders are gone.

### Added

- Hazard abilities and routines gain an optional `effect`: the damage,
  saving throw, spell and poison their text prints, as numbers, with `whole`
  saying whether the text adds a rule to them. 22 of the 32 hazards of GM
  Core carry it on 25 abilities and routines; 7 are whole (the electric
  latch and fireball runes, the poisonous mold's spore burst, the polymorph
  trap and three poisons in an affliction's form). Texts are unchanged; the
  stages of the three poisons are new strings.
- Subclasses, a new record type: the 1st-level choice of every class — its
  class and kind, the spells it grants by rank, its focus spells, tradition,
  trained skills, granted feat and abilities by level. Records live in
  `data/subclasses/`: the 69 first-level choices of Player Core (muses,
  rackets, doctrines, druidic orders, hunter's edges, patrons) and Player
  Core 2 (bloodlines, mysteries, causes, instincts, styles, methodologies,
  research fields), beside the 7 arcane schools and 5 theses.
- Vehicles, a new record type: space, crew, piloting checks, defences, speed
  and how the vehicle moves, collision and special abilities. Records live in
  `data/vehicles/`: the 23 vehicles of GM Core.
- Relic gifts, a new record type: each gift's aspect, tier, prerequisite and
  activations. Records live in `data/gifts/`: the 72 gifts of GM Core, six for each of its
  twelve aspects.
- "Heaven" joins the Reserved Material allowlist beside "Hell": a common
  English word (the heavens, heavenly), not claimable by itself.
- Hazards, a new record type: traps, environmental hazards and haunts with
  their Stealth, ways to disable them, defences and parts, abilities, Strikes,
  routine and reset. Records live in `data/hazards/`: the 32 traps,
  environmental hazards and haunts of GM Core.
- Afflictions, a new record type: diseases and curses with their saving
  throw, onset, maximum duration and stages (each with its duration), or a
  single effect; cursed-item templates carry their usage. Records live in
  `data/afflictions/`: the 14 diseases and 23 curses of GM Core, the seven
  cursed-item templates among them.
- The magic items of GM Core (524 records: runes, potions, oils, scrolls,
  talismans, staves, wands, worn and held items, specific weapons, armor and
  shields, cursed and intelligent items, structures and an artifact) and its
  14 actions (Influence, Discover, Invest an Item, the duel and vehicle
  actions and others). The forty-one items GM Core shares with Player Core 2
  stay the Player Core 2 records. Items named for places or beings of the
  setting are left out.
- `trait.incorporeal`, `trait.invested` and `material.orichalcum`, and sixty-five
  published records of Player Core, Player Core 2 and Monster Core (feats,
  spells, creatures, five classes and others), link the GM Core items, runes and materials
  their text names; only links changed.

### Fixed

- The poisonous mold gains the Floating Spores aura the book prints (5 feet,
  2d6 poison damage to a creature that enters or starts its turn in it),
  which it had been published without.
- Chemical Contagion, Expanded Splash and the berserker's cloaks link the
  subclass records their text names (a research field, an instinct); only
  links changed.
- Paragraph breaks around lists in the text of 88 records — spells (the
  battle forms among them), feats, actions, archetypes, staves, a skill, a
  condition, a gift, and the energy breath potions and madcap top, whose
  printed tables are kept as lists. Each list now stands a blank line from the text before
  and after it, and a sentence printed after a list is its own paragraph again
  instead of running on from the last item (Storm Lord's "In addition…",
  Strategic Assessment's "The GM can choose…"). Words and links are unchanged.
- 383 items (242 of Player Core 2, 141 of GM Core) — potions, elixirs, bombs,
  poisons, oils, talismans, scrolls, ammunition and other consumables — gain
  the activation the book prints in their stat header ("Activate [one-action]
  (manipulate)"), which they had been published without: its action cost or
  time, Cast a Spell, and traits. A bomb's activation keeps "Strike" as its
  text. The drakeheart mutagens' Final Surge moves to the second activation.
  Belladonna, fade band, ghost ink, everlasting adhesive, philosopher's stone
  and oil of dynamism take the cost or traits the book prints where the
  structured source differs and the errata is silent.

### Changed

- An item's `level` (and a variant's) may be up to 28: artifacts are printed
  above level 20, and GM Core's highest is level 28.

## 0.8.0 — 2026-10-10

### Changed — breaking

- Dragonhide is a material now. Player Core 2 prints it as one precious
  material, but it was stored as eleven `item` records that could carry neither
  its grades nor its Hardness table. Those eleven ids are removed —
  `item.dragonhide`, `item.dragonhide-armor`, `item.dragonhide-shield`,
  `item.dragonhide-object-*`, `item.dragonhide-armor-*`,
  `item.dragonhide-shield-*` and `item.dragonhide-buckler-*` (standard and high
  grade) — and `material.dragonhide` replaces them; `item.dragonplate` links to
  it. No migration map: the dataset has no consumer outside this project yet.

### Added

- Materials, a new record type, in two profiles. A `base` material is a row of
  the common materials table: its Material Statistics by thickness (`thin`,
  `item`, `structure`), each `{ hardness, hp, bt }` with `bt` absent where the
  book prints an em dash, and the row's Example Items column. A `precious`
  material is one of the craftable precious materials: its own `level`, the
  `grades` it is crafted in (low, standard, high) with the price per Bulk, the
  raw chunks it is sold as, the statistics of each grade by thickness, and the
  weapon, armor, shield, buckler and tower-shield gear each grade makes, with
  the Type lines' prices and Craft requirements. Records live in
  `data/materials/`: the eight base and six precious materials of GM Core, and
  dragonhide of Player Core 2.
- Chalice of justice and silver salve link the materials they name.

## 0.7.0 — 2026-10-05

### Changed — breaking

- A background is stored as the rare ones are printed, and a weapon's damage
  type may be a choice. `background.lore` and `background.feat` are no longer
  required; `background.boosts` may hold one to three entries instead of
  exactly two, and `background.skills` up to two instead of at most one;
  `weapon.damage` may carry `types` (two or more damage types, one of which the
  wielder chooses) instead of `type`. The validator no longer requires a
  background to grant a skill. The rare backgrounds of Player Core 2 and the
  tricky pick below use the new shape, so a consumer that assumed the old one —
  that every background has a `lore` and a `feat`, exactly two boosts and at
  most one skill, or that every weapon has `damage.type` — must handle it. Fields
  that were required are now optional and a field that was always present may be
  replaced by another, so by the README's Versioning section this is a
  major-level change. No id changes, so there is no migration map.

### Added

- `background.grants`: what a background gives beyond boosts, skills, a Lore
  and its one feat, in the shape of `ancestry.grants` — a `name` and a `text`,
  and optionally a `feat`, a `spell` or an `item` the entry points at. Optional
  addition to the background schema.
- The eight rare backgrounds of Player Core 2 (Amnesiac, Blessed, Cursed, Feral
  Child, Feybound, Haunted, Returned, Royalty) as the book prints them: one to
  three boosts, no Lore or feat where the book gives none, and what each grants
  besides in `grants`. Also Pilgrim, Driver (with the Fall 2024 errata's text)
  and the tricky pick, whose damage is a choice of three types.

### Changed

- Texts of the earlier books that name a rune, a universal monster ability, a
  creature or a ritual now link the record; a graded item links its own grade,
  and a plain item name links the ungraded item rather than one of its grades.
  "Healer's tools" in two feats links the plain healer's toolkit.
- Background texts follow the page: no comma before the Lore grant ("the
  Religion skill and the Scribing Lore skill") unless the page prints one, no
  line break inside a sentence, and the wording of the page where the source's
  differed and no errata covers it (twenty backgrounds, among them Guard, Noble,
  Scholar, Prisoner and Hermit). Bandit keeps "attribute boosts", as the errata
  for page 84 says.

## 0.6.0 — 2026-10-05

### Added

- Creatures, a new record type, and the universal monster abilities they name
  (`ability`). The first creatures are those of Monster Core that neither cast
  spells nor carry items. The validator checks that a Strike effect or a sense
  naming one of the creature's own abilities resolves, and that a size never
  appears among the traits.
- The Monster Core traits those creatures carry.
- A creature's `spellcasting`: its innate, prepared, spontaneous and focus
  spell blocks, each with a DC, an optional attack, and its cantrips, ranks and
  constant spells (at will or repeated, never both; slots; restrictions as
  printed). A DC is at least 1. A creature's sense may now be `{ spell }`, a sense a spell gives. Both are
  optional additions to the creature schema; the schema itself says which
  fields each kind of block takes.
- A creature's `items`, what its Items line says it carries (item or name,
  potency, runes, material, count, ammunition, a shield's statistics, a note),
  and a Strike's `item`, the carried item it is made with. A rune is the
  record of its own grade (`item.striking-greater`). The validator checks that
  a Strike's item is among the creature's items, that a rune is a record of
  category `rune` and an entry's own item is not one. Optional additions to the
  creature schema.
- Rituals, a new record type (`ritual`): rank, cast time, cost, secondary
  casters, the primary caster's skills with the proficiency each needs, the
  secondary casters' checks (a skill, a Lore, or a choice between them), range,
  area, targets, duration and heightened lines. A creature's `rituals`, the
  ritual line of its stat block: the DC, and under each printed rank the rituals
  it performs, as a record or, when the dataset has none, by printed name, with
  the rank it raises one to and any restriction. The validator checks that a
  ritual performed heightened is raised above the rank of its line. Optional
  addition to the creature schema.
- A ritual's conditions on its checks and casters, and its requirements. A
  secondary check that is one skill or a choice takes an optional `note`, the
  condition as printed ("whichever isn't used for the primary check"); the
  number of secondary casters takes an optional `secondaryCastersNote` ("or
  more", "must be the ritual's target"), only with `secondaryCasters`; a ritual
  takes optional `requirements`, as a spell has. A primary check's `rank` is now
  optional, absent only when the book prints none. Optional additions to the
  ritual schema.

- A creature's damage and effects, in the shapes the book prints them: a
  damage part may carry `types` (a choice of two or more damage types) instead
  of `type`, and a `note` (a qualification as printed); a `damage` entry may be
  `{ choice }` between two or more plain parts; a Strike's effect may be
  `{ item }` (a poison or venom the Strike delivers) and an own or universal
  ability effect may be `instead: true` (offered in place of the damage; the
  validator checks that the Strike has damage). Two smaller gaps: a creature's
  `immunitiesNote` (a parenthesis or a clause the Immunities line prints; the
  `immunities` may then be absent) and a spell entry that is only a `{ name }`
  (a line that names no spell of the dataset). Optional additions to the
  creature schema.

### Changed

- `weapon.damage.type` takes its list of damage types from `common.schema.json`,
  where a creature's Strike reads the same one. No record changes.

## 0.5.0 — 2026-10-01

### Added

- Pathfinder Player Core 2: its eight classes, eight ancestries with their
  heritages, feats (archetype feats included), spells, actions, backgrounds
  and items, and the Reserved-Material review that goes with them.
- The fifty GM Core traits that Player Core 2's items point at (splash,
  invested, staff, talisman and the like).
- Archetypes, a new record type: the eight of Player Core and the forty-three
  of Player Core 2. Each lists its feats with the level it offers them at, and
  a multiclass archetype names its class, so the rule that a class cannot take
  its own multiclass dedication can be read from the data. The validator checks
  that every archetype has one dedication and that every archetype feat belongs
  to an archetype.

### Changed

- Composite Longbow and Composite Shortbow are level 1, as the book's Fall 2024
  errata (Player Core, page 281) says; the 0.3.0 entry that set the shortbow to
  0 went by the first printing.
- Records now follow Paizo's errata where the source text carries it: Devise a
  Stratagem (no fortune trait on the action; the Strike gains it), Medusa's
  Scream (Hardness 13, HP 52, BT 26), the definition of the aeon trait, and the
  Player Core 2 corrections to Impressive Mount, Quaking Stomp and Spellhorn
  Kobold.
- The closing "<Name> leads to..." and "Feats that require <Heritage>..." lists
  the source appends to a feat or a heritage are no longer part of the text:
  they are a reverse index of prerequisites, not text of the book.
- Text glitches corrected: italic markers left around words, a word glued to
  the next, a craft requirement printed twice, and one misspelled name and id
  (Certain Stratagem).

## 0.4.0 — 2026-09-27

### Added

- Feats the book lets you select more than once carry `repeatable: true`.

## 0.3.0 — 2026-09-27

### Added

- Record type `package`: the Quick Equipment Packages of Player Core, one per
  class.
- Nineteen Player Core weapons the first import missed, among them the spear,
  the staff, the shortbow and the glaive: the structured source filed their
  Remaster printings under a later book.

### Changed

- Elven Weapon Familiarity and Gnome Weapon Familiarity now link the weapons
  they name that the first import had missed; their `review` is now
  `assistant`, since the reviewer checked the relinked text.
- Composite Shortbow's level is corrected to 0: the book prints every weapon
  at item level 0.

## 0.2.0 — 2026-09-26

### Changed — breaking

- A weapon trait printed with a parameter no longer keeps that parameter in
  its slug. Twenty-seven records — all of them weapons — change: `traits`
  now lists the base trait and the new `traitValues` field carries the
  parameter. The sixteen affected slugs:

  | was | `traits` | `traitValues` |
  |---|---|---|
  | `attached-to-shield` | `attached` | `shield` |
  | `deadly-d6` / `deadly-d8` / `deadly-d10` | `deadly` | `d6` / `d8` / `d10` |
  | `fatal-1d8` / `fatal-1d10` / `fatal-1d12` | `fatal` | `1d8` / `1d10` / `1d12` |
  | `jousting-1d6` | `jousting` | `1d6` |
  | `thrown-10-ft` / `thrown-20-ft` | `thrown` | `10` / `20` |
  | `two-hand-1d10` / `two-hand-1d12` | `two-hand` | `1d10` / `1d12` |
  | `versatile-b` / `versatile-p` / `versatile-s` | `versatile` | `bludgeoning` / `piercing` / `slashing` |
  | `volley-30-ft` | `volley` | `30` |

  None of those sixteen ever had a record. A consumer reading `traits` and
  resolving each slug against `data/traits/` saw thirty-two references that
  pointed at nothing, and could not recover the parameter — which is the
  rule itself: `trait.deadly` states that the weapon adds a damage die "of
  the listed size".

- A feat prerequisite the book prints as a list of alternatives is no longer
  prose. The new `any` kind holds the branches, and a reader that switches on
  `kind` meets a value it has not seen before — the reference reader raises on
  an unknown kind rather than ignoring it, so this is a breaking read.

  ```json
  { "kind": "any", "of": [
    { "kind": "proficiency", "target": "skill.occultism", "rank": "master" },
    { "kind": "proficiency", "target": "skill.religion",  "rank": "master" }
  ] }
  ```

  A branch is itself a prerequisite of any kind, there are always at least two
  of them, and no two are the same. Seven records take this form:
  `feat.break-curse`, `feat.impossible-polymath`, `feat.magical-shorthand`,
  `feat.quick-identification`, `feat.quick-recognition`, `feat.recognize-spell`
  and `feat.trick-magic-item`.

- A proficiency prerequisite's `target` is no longer always a skill id.
  Perception and the saving throws are proficiencies with no record of their
  own — they are not skills — and are now named by the flat keys a character
  sheet keys its proficiencies by: `perception`, and `save.fortitude` /
  `save.reflex` / `save.will`. Five entries use them, in `feat.blind-fight`,
  `feat.expeditious-search`, `feat.legendary-shot` and
  `feat.master-spotter-ranger` (Perception), and `feat.evasiveness-rogue`
  (`save.reflex`). `perception` carries no dot and so is not id-shaped at all;
  code that assumed `target` would always resolve against `data/` was reading
  a coincidence of the corpus, not a rule. Nothing resolves them, and the
  validator does not try to — it checks the spelling against a closed list
  instead. The list grows only when a record needs it: a weapon or armour
  category (`attack.martial`, `defense.light`) and the class DC belong to the
  same namespace, but no prerequisite has asked for one yet.

  Across both changes twelve feat records lose a prose prerequisite, and the
  twelve `feat.<id>.prereq.N` strings behind them leave `i18n/en.json`. Feat
  prerequisites now count 140 text (was 152), 146 proficiency (was 141), 7
  `any` (was 0), and an unchanged 181 feat and 15 attribute.

  What stayed prose, deliberately: `feat.seasoned` names Alcohol Lore and
  Cooking Lore, which have no records of their own (only `skill.lore` does), and
  structuring the two branches that do resolve would state a weaker condition
  than the book prints. Conditions counted over a set ("trained in at least one
  skill", "expert in a skill with the Recall Knowledge action") have no form
  here yet, and conditions that only a built character can answer ("the skill
  associated with your patron's tradition", "your deity's favored weapon") are
  not facts about the record at all.

- The validator no longer resolves a trait slug by shortening it at hyphen
  boundaries until something matches. That heuristic is what let the thirty-two
  dangling references pass. An id in this dataset carries no meaning in its
  structure: slug collisions are resolved by hand, so a later book may mint a
  slug that breaks any such parse.

### Added

- `traitValues`, an optional object on every record's envelope: base trait
  slug → the parameter that trait was printed with, normalised to this
  dataset's notation (feet as a bare number, a damage type as its full name,
  a die as `NdM` or a bare `dM`, an item as its slug). A validator check
  requires every key to be among the record's own `traits`.
- Two record types for a wizard's 1st-level choices, with schemas of their
  own: `school` (`data/schools/`, seven arcane schools) and `thesis`
  (`data/theses/`, five arcane theses), all from Player Core. Both name the
  class in `class` and the level they are chosen at in `level`. A school also
  carries `curriculum` — its cantrips and one spell list per rank — and
  `schoolSpells`, its initial and advanced focus spells; the school of unified
  magical theory has no curriculum and sets none. A reader that enumerates
  the type folders sees two new ones.
- `refSpell` in `common.schema.json`, a reference to a spell record.
- `spellcasting`, an optional block on a class record: `kind` (prepared or
  spontaneous), `source` (a spellbook or the tradition's list; a repertoire
  is coming with the first spontaneous class), `tradition`, and `slots` —
  the spells-per-day table as twenty rows, one
  per level, each with its cantrips and a slot count per spell rank. A class
  that keeps a spellbook adds `spellbook` (what it holds at 1st level and how
  many spells each level adds); the wizard adds `curriculum`, the rule its
  arcane school's curriculum follows. Only the wizard carries the block in
  this release; the other casters keep `proficiencies.spellcasting` and
  `traditions` alone until their tables are imported.

### Migrating

Reading `traits` and ignoring `traitValues` is valid and now resolves
everywhere. Code that matched the literal slugs in the table above must read
the base slug and the parameter separately. Rendering the trait line as the
book sets it means composing it from the base trait's name and the value —
`"10"` back to "10 ft.", `"piercing"` back to "P".

Reading a prerequisite by its `kind` must now handle `any` — recursively, since
a branch may itself be one. A reader that cannot evaluate alternatives should
treat the whole entry as unverifiable rather than picking a branch: the record
states that any one of them suffices, and no one of them is the condition.

A `target` is a skill id, `perception`, or `save.fortitude`/`save.reflex`/`save.will`.
Resolving it against `data/skills/` still works for every skill; the other four
spellings have no record and must be matched literally.

A parameter that names an item (`attached` → `"shield"`) is a slug describing
what the weapon attaches to, not a reference to an item record — there is no
`item.shield`. Nothing resolves it, and the validator does not try to.

`traitValues` is a new property, so a reader that rejects unknown properties
rather than ignoring them will fail on the twenty-seven records that carry it
— and, if it loads the corpus eagerly, on the corpus. That is worth knowing
before upgrading: the first consumer to take this release hit exactly that,
and being told beats being skipped. Teach the reader the field, or configure
it to ignore what it does not know.

### Fixed

- Markup the import's upstream source writes in its own notation, which this
  dataset's grammar has no rule for and a reader can only render as literal
  text. Thirty-eight records change.

  - Five references written in that source's `{{type id "label"}}` enricher
    syntax become ordinary `[[id|label]]` references, in `spell.sunburst`,
    `spell.crisis-of-faith`, `spell.goblin-pox` and `spell.mad-monkeys`
    (twice). Each points at the record its label names.
  - Nine records drop a `## …` line left stranded when a table this dataset
    does not carry was omitted: it was that table's caption.
    `action.treat-wounds` and `feat.specialty-crafting` drop the table's `*`
    footnote with it, which qualified a row that is no longer there.
  - `ancestry.human` was publishing its body exactly as the source wrote it —
    `<ul><li>` lists, stray blank lines and all — because one malformed
    heading tag had stopped the conversion. Its lists are now `- ` items and
    its paragraphs read like every other ancestry's.
  - `item.tower-shield` drops a `<sup>2</sup>` marker footnoting an omitted
    table, and gains the `[[action.take-cover|Take Cover]]` reference that the
    same failure had been publishing as a raw link.
  - `feat.initiate-warden`, `feat.advanced-warden`, `feat.masterful-warden`
    and `feat.peerless-warden` drop an absolute link to a search page on the
    source's website. The label stays as plain text: no record here stands for
    "every spell with the warden trait".
  - Seventeen items drop the bare `---` the source prints between an item and
    its variants. This grammar has no horizontal rule, and the blank line
    either side already separates the paragraphs.

  No rules text is added or removed, other than the two table footnotes named
  above. All 6310 strings were swept afterwards, and no markup outside the
  grammar the README documents appears in any of them.

### Also in this release

Three action records — `action.drain-bonded-item`, `action.fire-breath` and
`action.jinx` — gain `edited: true` and an `editNote` they have carried in the
import pipeline since the previous release without the published copies
catching up. Bookkeeping fields only: no rules text, stat or shape changes.

The four spells and three warden feats listed under Fixed move from
`review: "auto"` to `review: "assistant"`, and the five `item.barding` records
carry a reworded `editNote`. Both follow from the fix above being reviewed
rather than automatic; neither touches rules text.

## 0.1.0+2023-first

First import: Player Core, 2212 records and 6310 English strings.
