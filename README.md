# orc-rules-data

Machine-readable rules of the Pathfinder Second Edition Remaster, published
under the ORC License. Engine-neutral: plain JSON plus JSON Schema, no runtime.

## Layout

- `data/<type>/<id>.json` — one record per file. Types: trait, condition, skill,
  action, feat, feature, ancestry, heritage, background, class, spell, item,
  subclass, package, archetype, ability, creature, ritual, material,
  affliction, hazard, gift, vehicle, table, family, adjustment, scale.
- `i18n/en.json` — every human-readable string, keyed `<id>.<field>`.
- `schema/` — JSON Schema (draft 2020-12) for every record type.
- `books.json` — source books, page counts and known rules revisions.
- `reserved/` — hashed list of Paizo Reserved Material terms that must never
  appear in the data, plus an allowlist for false positives.
- `validator/` — the checks run in CI (`npm run validate`).
- `tools/` — maintainer tooling; not needed to use the data.
- `migrations/` — id migration maps for major versions.

## Using the data

Download the archive attached to a release tag (`vX.Y.Z+<revision>`), or add
this repository as a git submodule pinned to a tag. Read `data/` and
`i18n/en.json`; resolve references by id. Text fields contain light markup:
`[[id|label]]` links to another record and `{1a} {2a} {3a} {r} {f}` are action
cost tokens.

## Conventions

- `source.page` is the printed page number of the book named in `source.book`.
- Items with `variants` (for example potions by strength) carry the lowest
  variant's `level` and `priceCp` at the top level; each variant lists its own.
- An item's `activations` list each way it can be activated; an item may print
  several, and each may be named. An activation states how it is spent — an
  action cost in `actions`, a duration in `time`, or `castASpell: true` — and
  carries its own `traits`, which are what the rules key on: `manipulate`
  provokes a reaction, `concentrate` can be disrupted. These are separate from
  the item's own traits in the envelope.
- `review` says who vouched for a record. `"auto"` means it passed the
  automated cross-checks and nothing else; `"assistant"` means an AI
  assistant checked it against the sources and left a note saying what it
  found; `"human"` means a person verified it against the book. Class and
  ancestry records may not be `"auto"`. Every record in the first import is
  `"auto"` or `"assistant"` — no human sign-off has happened yet. An
  assistant's edit made without a recorded reviewer is counted as
  `"assistant"`, so the field understates rather than overstates.
- `ancestry.languages` holds language identifiers (lowercase slugs), not
  display names.
- `ancestry.senses` carries what the book prints in the ancestry's own entry —
  darkvision or low-light vision — beside its hit points and speed.
- `ancestry.grants` is what the ancestry hands every member at 1st level beyond
  its statistics: the dwarf's free clan dagger (with `item` pointing at the
  record), the halfling's Keen Eyes. A sense is not repeated here.
- A spellcasting class names its tradition in `proficiencies.traditions`, or
  sets `traditionsVary` when the character's own choice fixes it.
- A spellcasting class may describe how it casts in `spellcasting`: prepared or
  spontaneous, where its spells come from, and its spells-per-day table as twenty
  rows (index = level − 1); a class that keeps a spellbook adds `spellbook`, what
  it holds at 1st level and gains per level. A school's curriculum slots are not
  in that table — `spellcasting.curriculum` states the rule that adds them.
- A ranged weapon points at the ammunition it fires in `weapon.ammunition`.
- A record that sheds light carries `light`: on the item, spell, feat or
  subclass itself, on the activation or heightened entry that sheds it, or on a
  creature's ability. `bright` is the radius of bright light in feet (0 when the
  source sheds only dim light), `dim` the outer radius of its dim light (a torch's
  20 feet and "the next 20 feet" is 40), `shape` what the text prints (radius,
  emanation, cone), `minutes` how long the light itself lasts when the text says,
  `fuel` what it burns (a lantern's oil) and `closable` that it can be covered,
  shut or put out and brought back. Only what the text prints is stored: when it
  names no dim light there is no `dim`, and the book's rule applies — a source
  sheds dim light to double its bright radius. A record that sheds another's
  light ("like a torch", "the effects of a light cantrip") says so with `as` and
  that record's id instead of numbers; it lends only its `bright`, `dim` and
  `shape` (a sprite that sheds light like a torch does not go out after the
  torch's hour), and a spell lends its light at the rank the referring text
  sets. Whether the light is magical follows from
  the record's traits.
- A record that makes darkness carries `darkness`: its `radius` and `shape`
  (burst, emanation), what the light in it `becomes` (darkness, or dim where it
  was bright), how it treats magical light (`magicalLight`: `"rank"` suppresses
  magical light of its rank or lower; `counteract` carries a printed rank and
  modifier; absent, the darkness trait's own rule), `opaque` when light cannot
  pass through it, and `darkvision: "concealed"` when darkvision sees through it
  only as concealed. Non-magical light in it goes out by the darkness trait.
- A feat or a heritage may carry `climb` and `fall`: what its text prints about
  climbing and falling, and nothing else; every other part of its effect stays in
  the text. `climb` has `notOffGuard` (not off-guard while Climbing) and
  `successIsCritical` (a success to Climb is a critical success), at least one of
  the two. `fall` is exactly one of three kinds: `shorter` (falls count as shorter:
  the `skill`, the feet at `trained`, `expert` and `master`, and `legendaryNoDamage`
  when a legendary creature takes no damage), `noDamage` (no damage from a fall of
  any distance, with `freeHand` when that needs a free hand), or `halfDistance`
  (falling damage as though from half the distance). A heritage that grants a feat
  repeats that feat's fields, because the grant itself is not modelled.
- A spell may carry `effect`: what the spell does, as structured parts, in
  the words the vocabulary has and nothing else. `parts` lists them in print
  order, each of one of eleven kinds: `damage` (dice, type or a choice of
  `types`, `persistent`), `condition` (a condition record, its value and
  duration, on the target or on the caster), `push`, `heal`, `tempHp`,
  `modifier` (its `stat` `speed` is all of a creature's Speeds, `speed:land` the
  land Speed only), `weakness`, `resistance`, `temporaryImmunity`,
  `restriction` (the target, or the caster with `who: self`, cannot use
  what `cannot` names, `reactions` or `actions`, for a `duration`) and
  `fastHealing` (a `value`, a `duration`, `heighten`). A `damage` part may carry
  `byDegree`: what the book prints for each degree of success as a share of the
  damage (`criticalSuccess`, `success`, `failure`, `criticalFailure`; a degree
  left out deals none), in place of the basic-save or attack scale; it never
  stands beside `on` or `doubleOnCritical`. A `damage` part may carry `to`
  (`living` or `undead`), the one kind of creature that takes the damage, and
  `asMaterial` (`silver` or `cold-iron`), the material the damage counts as
  made of. A `modifier` part may carry `against`: the trait record id of the
  effects it applies against (a bonus to saves against fear effects). A `tempHp` part may carry `who` (`self` when the caster
  gains them; the target when absent). A `push` part carries `upTo` when the
  book prints "up to" the distance, so the caster may push less. `on` names the
  degrees of success a part applies on: the target's for a saving throw, the
  caster's for a spell attack. A `damage` part without `on` or `byDegree` follows the scale
  the roll implies — the rule for basic saves (nothing, half, full, double) or,
  for an attack, full and double — which is the reader's rule, not data.
  `heighten` says how a part grows (`every` so many ranks, by `dice` or by a
  flat `value`). `range`, `area`, `targets` and `duration` repeat the printed
  strings as structure; a part without a `duration` of its own lasts as long
  as the block's. `duration` and a `temporaryImmunity` part count hours as
  structure (`{ "hours": n }`, `hours`); days and "until your next daily
  preparations" stay in the text. A block or a variant carries `projectiles`
  when the spell makes a number of them for each action spent casting it
  (`perAction`, with `heighten` adding more); beside `projectiles`, `targets`
  is per projectile: each projectile is aimed at a target, possibly the same
  one, and damage to one target adds up before resistances and weaknesses. A spell cast with one to three actions lists its
  `variants`, one per action count, each overriding what differs; a variant's
  `parts`, when it has them, replace the block's parts. When the
  stat block prints no defense but the text names a saving throw, the block
  carries its own `defense`; it is never given beside the record's. A spell
  with no defense at all, neither the record's nor the block's, hits
  automatically: its parts apply with no roll. A
  `heightened` entry may carry a full `effect` that replaces the block from
  its rank up. `whole` says whether the text adds a rule beyond the structure.
  A reader sees three states: `whole` and every part known, the spell is
  playable from data; `whole` with a part the reader does not know, it is
  playable in part and the unknown part is a gap; not `whole`, the text
  carries a rule the structure does not and must be read. Every rank, 0 to 10,
  of the spells from the source books read so far is classified: a spell has
  a block, or the importer records why it has none; other books' spells are
  not yet read. A classified spell without `effect` has nothing the
  vocabulary can say, or a block would misstate its stat block.
- Text markup: paragraphs are separated by a blank line, lists use `- ` at
  line start, emphasis uses `**bold**`; links `[[id|label]]`; action tokens
  `{1a} {2a} {3a} {r} {f}`.
- Versatile heritages (belonging to no single ancestry) set `versatile: true`
  instead of `ancestry`.
- An ancestry feat for a versatile heritage sets `versatile: true` instead of
  `ancestry`, the same way the heritage itself does.
- A class's 1st-level choice — a wizard's arcane school or thesis, a bard's
  muse, a sorcerer's bloodline, a rogue's racket, a champion's cause and the
  like — is a `subclass` record of its own, not a feat or a feature. It names
  its class in `class`, what the class calls the choice in `kind` and the level
  it is chosen at in `level`. What the book prints as lists is structured:
  `grantedSpells` (cantrips and one list per rank: a school's curriculum, a
  bloodline's sorcerous gifts, a mystery's granted spells, a muse's spell, the
  spell a witch's familiar learns), `focusSpells` (initial, advanced, greater:
  school, bloodline and revelation spells, a patron's hex cantrip),
  `tradition`, the `skills` it trains outright, the `feat` it grants, the
  `keyAttribute` it lets the character choose besides the class's own (a
  ruffian's Strength) and `features`, its abilities by level. Everything else — doctrines, blood
  magic, edicts and anathema, a mystery's curse — is in `text`. The school of
  unified magical theory sets no `grantedSpells`.
- An `archetype` lists its feats in `feats` as `{ level, feat }` entries, the
  way a class lists its features: every feat the book prints for it, the
  dedication included, at the level the archetype offers it — the feat's own,
  or the one the book's Additional Feats list gives (Poison Resistance is a
  2nd-level feat the assassin takes at 4th). A feat can belong to several
  archetypes; its own record does not name them. A multiclass archetype names
  its class in `class`, and a member of that class cannot take its dedication
  feat. Every archetype lists exactly one feat with the `dedication` trait, and
  every feat with the `archetype` trait is listed by some archetype.
- A `package` is a Quick Equipment Package: the gear a class starts with. `items`
  lists the base package as `{ item, count }` entries (ammunition is priced per
  ten, so 20 arrows is `count: 2`); `options` lists what the book prints under
  Options — `oneOf` is a choice between `sets` with a `default`, `optional` is one
  purchase, `unresolved` is an option the dataset cannot express (it carries only
  a `note`). Price and money left over are not stored: sum the items' `priceCp`,
  an item without one is free. The printed package price covers `items` only;
  every option costs extra. A `oneOf`'s `default` is the set a "take the
  package" action preselects, and its items are bought on top of the base.
- An action without an action cost must carry the exploration or downtime
  trait, or set `variable: true`.
- A feat that appears on several classes' feat lists sets `class` to an array
  instead of a single id.
- A feat the book lets you select more than once sets `repeatable: true`;
  absent means once.
- A class skill choice the book enumerates (e.g. "Trained in your choice of
  Acrobatics or Athletics") is listed in `proficiencies.skills.choices[].from`;
  one that depends on a deity or subclass the dataset cannot enumerate is
  described in `proficiencies.skills.choices[].text`.
- A focus spell may omit `traditions`: its tradition is that of the class
  that granted it, not a property of the spell itself.
- A spell may set `traditionsVary: true` instead of `traditions` when the
  book fixes no tradition because the caster's own choice (a patron, a
  subclass) determines it, e.g. a witch's hexes printed as ordinary cantrips.
- A spell's `trigger`, `requirements` and `cost` are i18n keys, the same as
  an action's.
- A weapon trait printed with a parameter (e.g. "deadly d8", "versatile P")
  lists the base trait in `traits` (`deadly`, `versatile`) and carries the
  parameter in `traitValues`, keyed by that base slug. The parameter is
  normalised to this dataset's own notation rather than the book's: a range
  is a bare number of feet (`thrown` → `"10"`), a damage type is its full
  name (`versatile` → `"piercing"`), a die is `NdM` or `dM` (`fatal` →
  `"1d12"`, `deadly` → `"d10"`), and a parameter that names an item is that
  item's slug (`attached` → `"shield"`). Every trait slug resolves exactly;
  nothing in this dataset may be derived from the structure of an id.
- `text` is optional: a record the book prints as a bare stat line (e.g. Bedroll,
  Chalk) carries no `text` at all rather than an empty one.
- `weapon.damage.dice` may be a plain positive integer (e.g. `"1"`) instead of
  `NdM` for a weapon whose damage is a flat number, not a die roll.
- `weapon.damage` is `{ dice, type }`, or `{ dice, types }` for a weapon whose
  damage type is a choice: a modular weapon ("1d6 modular", trait "modular B,
  P, or S") carries `types`, an array of two or more distinct damage types in
  the order printed, and no `type`. Exactly one of the two is present, so a
  consumer must not assume `damage.type` exists.
- A background carries what the book prints for it and nothing else. `boosts`
  holds one to three entries (two for an ordinary background; the feral child
  has one, the amnesiac three) and `skills` up to two. `lore` and `feat` may be
  absent: an ordinary background trains one Lore and gives one skill feat, but
  several rare backgrounds print neither, or only one of them, and the record
  does not invent what the page lacks. A consumer must handle both being
  missing.
- A background's trained skill may instead be a choice, in the same shape as a
  class's `proficiencies.skills.choices`. A background may train no skill at
  all (the amnesiac): `skills` is then empty and there are no `choices`.
- `background.grants` is what a background gives beyond boosts, skills, a Lore
  and its one feat, in the shape of `ancestry.grants`: each entry has a `name`
  and a `text`, and may point at a record with `feat` (a further feat; `feat`
  itself stays a single reference), `spell` (an innate spell) or `item`. An
  entry with no reference is an ability printed in the background itself — a
  reaction, a free action, senses.
- A `creature` is a stat block as structure. Its numbers are plain fields
  (`level`, `attributes`, `ac`, `saves`, `hp`, `speeds`, `perception`); a
  qualifier the book prints beside a number ("13 when broken", "+2 status to
  all saves vs. magic") is kept as text in that field's `note`, not parsed.
- A creature's `perception.senses` entry is `{ ability }`, `{ own }` or
  `{ text }`; an `{ ability }` sense may carry `text` too, when the stat block
  prints more than the ability's own name ("greater darkvision").
- A creature's size is in `size` and never among its `traits`: the book prints
  it in the trait line, but it has no glossary entry, and the rules compare
  sizes as a scale. The same holds for rarity, which is the envelope's `rarity`.
- `creature.strikes` lists each Strike with its attack `bonus`, its `traits`
  (a parameter such as reach in `traitValues`, a ranged Strike's distance in
  `range` or `rangeIncrement`, its `reload`) and its `damage` parts as
  `{ dice, type }` (`persistent: true` for persistent damage, `splash: true`
  for splash damage). A part has `type` or, when the book offers a choice of
  type ("2d12 bludgeoning, piercing, or slashing"), `types`: an array of two or
  more distinct damage types, the one chosen when the Strike is made. A part
  may carry a `note`, a qualification as printed that the import does not read
  ("depending on object", "of the same type", "if the target is undead", "or
  2d4 spirit vs. an unholy target"). A `damage` entry may also be `{ choice }`:
  two or more plain parts (never another choice) of which the Strike deals one
  ("1d6 vitality or 1d6 void"). `effects` is what the Strike does besides
  damage, each entry exactly one of `{ ability }` (a universal ability), `{ own }`
  (one of this creature's abilities, by its `id`), `{ item }` (an item the
  Strike delivers, a poison or a venom: "plus lethargy poison"), `{ text }` or
  `{ choice }`. An `{ ability }`, `{ own }` or `{ item }` effect may carry `text`
  too, when the stat block prints more than the name: "Improved Grab" (one
  universal record covers Improved Grab, Knockdown and Push), "Push 10 feet",
  or the damage printed beside an own ability ("2d6 energy damage (see draconic
  bite)"). An `{ ability }` or `{ own }` effect may be `instead: true`: the
  damage line offers it in place of the damage ("1d8 piercing or bola bolt"),
  so the Strike deals either the damage or what the ability says; the validator
  checks that the Strike has damage. A `{ choice }` is an array of two or more
  of those plain effects (never another choice) and means the creature picks
  one when the Strike hits ("Grab or Knockdown"). The book prints a precious
  material among a Strike's traits ("cold iron"); it is not a trait and goes in
  the Strike's `material`, the same slug a weakness or an exception names.
- A creature's `resistances` and `weaknesses` are `{ type, value }` entries.
  When the book prints what bypasses one as a plain list ("except adamantine
  or bludgeoning") it is `except`, an array of slugs (damage types, materials,
  traits); `note` keeps any qualification that is not such a list ("double
  resistance vs. non-magical"). Resistance to all damage is the type
  `all-damage`. When the stat block prints, where a type and a number would go,
  the name of one of the creature's own abilities ("Weaknesses light
  vulnerability"), the entry is `{ own }` — that ability's id, with no value —
  and the ability states the rule.
- `creature.abilities` holds the creature's own abilities in print order, each
  with an `id`, a `name` and a `section` that says where in the stat block it
  stands: `top` (above the first rule), `defense` or `offense`. The header is
  structure — `actions`, `traits`, `aura`, `trigger`, `frequency`,
  `requirements` — and the effect is `text`. An entry that is an instance of a
  universal ability (Trample, or an aura of its own that links the generic
  Aura) says so in `ability`, and keeps the action cost and traits it is
  printed with; its `text` is the creature's own parameters (a DC, a size).
- An `ability` is a universal monster ability — Grab, Darkvision, Trample —
  defined once and pointed at by every creature that has it.
- A creature's `immunities` are slugs. What the Immunities line prints that is
  not a plain name goes in `immunitiesNote`, as printed: a parenthesis ("electricity
  (see lightning drinker)": the name is also in `immunities`) or a clause
  ("effects that would transform their body or soul to an undead": only the
  note, and `immunities` may then be absent).
- A creature's `languages` are identifiers, as an ancestry's are; what the book
  prints after them (telepathy, "can't speak any language") is `languageNote`.
- A creature's `spellcasting` lists the stat block's spell blocks in print
  order. A block has a `kind` (`innate`, `prepared`, `spontaneous` or `focus`),
  a `dc` and, when the book prints one, an `attack`. Every kind but `focus` has
  the `tradition` its heading names; a `focus` block ("Cleric Domain Spells 1
  Focus Point") has instead the printed `name` of the block and its
  `focusPoints`, and no tradition. The spells are `cantrips` (`{ rank, spells }`,
  the rank the cantrips are heightened to), `ranks` (an array of `{ rank, spells }`)
  and `constant` (the same, for "Constant (5th)" lines); a block lists at least
  one spell. A spell is `{ spell }`, a reference to a `spell` record, with
  `atWill: true` for "(at will)", `count` for "(×3)" (two or more; no `count`
  means once) and `note` for any other restriction as printed ("self only",
  "animals only"). A spontaneous block's rank may carry `slots`, the "(2
  slots)" the book prints after a rank's last spell; no other block has them.
  When a line names no spell of the dataset but a choice of one ("one spell
  based on donor soul's personality trait (see sidebar)") the entry is `{ name }`
  alone: the printed words, parenthesis included, with no `count` and no
  `atWill`. Whatever the book prints that is no spell (a ritual, an item) is not here.
- A `ritual` is a rite of the Rituals chapter (Geas, Collective Memories, Demonic
  Pact), cast over `cast` ("1 day") for an optional `cost`, with `secondaryCasters`
  (a number, at least 1; absent means none) beside the primary caster, and
  `secondaryCastersNote` for what the book prints after the number ("or more",
  "must be the ritual's target"; only with `secondaryCasters`). The
  `primaryCheck` is an array of `{ skill, rank?, note? }` alternatives: the primary
  caster rolls whichever skill they prefer, needing the proficiency `rank` in it
  (`note` is a condition the book prints beside the rank, "you must be a demon";
  `rank` is absent only when the book prints none, which a person has confirmed).
  The `secondaryChecks` are what the secondary casters roll, each entry a
  `{ skill }`, a `{ lore }` (the printed name of a Lore, which has no record) or
  a `{ oneOf }` of two or more of those when the book offers a choice; a `{ skill }`
  or a `{ oneOf }` may carry a `note`, the condition the book prints after it
  ("whichever isn't used for the primary check"). The outcomes of the checks
  stay in `text`. `requirements`, `range`, `area`, `targets`, `duration`
  and `heightened` are the spell's own. A ritual's `rank` is its own rank, 1 to
  10.
- A creature's `rituals` is the stat block's Rituals line: the `dc` and, per
  printed rank, the rituals the creature performs. A line is `{ rank, rituals }`
  and an entry is `{ ritual }`, a reference to a `ritual` record, or `{ name }`
  when the dataset has none (a ritual whose Remaster version is printed in a
  book the dataset does not hold); never both. `heightened` is the rank the
  stat block raises the ritual to ("geas (5th)" under the 3rd-rank line), always
  above the rank of its line, which the validator checks; `note` is any other
  restriction as printed ("see Skeletal Lore").
- A creature's `perception.senses` entry may also be `{ spell }`: a sense that
  a spell gives the creature (truesight, see the unseen), with the `acuity` and
  `range` the stat block prints.
- A creature's `items` is the stat block's Items line, one entry per carried
  thing in print order. An entry is `{ item }`, a reference to an `item`
  record, or `{ name }` when the dataset has no record for it or the book's
  name for it is not the item's ("baton" for a club); at least one of the two.
  What the line prints around the name is structure: `potency` ("+1"), `runes`
  (`[{ item }]`, the runes in print order; a grade is a record of its own,
  "greater striking" is `item.striking-greater`), `material`
  (the slug a Strike's `material` also uses), `count` ("(4)", "(2 doses)"; two
  or more, absent means one), `ammunition` ("(20 arrows)": `{ item | name,
  count }`, named once: by its record or by its printed name, never both), a shield's `hardness`, `hp` and `bt` (all three or none) and
  `note` for any other parenthesis, as printed ("see sidebar"). `potency` and
  `runes` and `material` belong to an entry that has `item`. A rune is a record
  of category `rune`, and an entry's own `item` is not one; the validator checks both.
- A Strike's `item` is the item of the creature's `items` it is made with. The
  validator checks that it is there.
- Creatures in this release are those without rituals; those follow once they
  are modelled. A creature record has no `text` yet: descriptive lore is not
  imported.
- A `material` is a row of the GM Core materials chapter, and its `class`
  splits the two shapes the book prints. A `base` material (Wood, Paper,
  Glass) carries the Material Statistics table in `hardness`, keyed by the
  thickness the row's name encodes (`thin`, `item`, `structure`), each
  `{ hardness, hp, bt }` with `bt` absent where the book prints an em dash,
  beside `exampleItems`, the row's Example Items column. A `precious`
  material (Adamantine, Silver) is craftable in grades: its own `level`; the
  `grades` it comes in, `{ grade, level, pricePerBulkCp }` for the grade's
  minimum level and its price per Bulk; `raw`, the chunks it is sold as
  (`{ name, priceCp, bulk }`); `hardness` keyed by thickness and then by
  grade; and `gear`, keyed by what the grade makes (`weapon`, `armor`,
  `shield`, `buckler`, `tower-shield`), each kind holding the section's own
  `text`, if it prints one, and per grade the Type line's `level`, `priceCp`,
  `pricePerBulkCp` and `craft` requirement. Prices are integer copper pieces.
- An `affliction` is a disease or a curse (`kind`). Its `save` is the saving
  throw (`type`, and `dc` unless the book prints a rule instead, which is
  `saveNote`); `onset`, `maxDuration` and each stage's `duration` are
  `{ amount, unit }`. It has either `stages` — in order, each a text and,
  except a final "death", a duration — or a single `effect`. A cursed-item
  template has `usage` ("curses a ring, staff, or wand") and an `effect`, and
  no save.
- A `hazard` is a trap, an environmental hazard or a haunt (`kind`), `simple`
  or `complex`. `stealth` is the DC (or, for most complex hazards, the
  modifier) to notice it, with the minimum proficiency `rank`; `disable` lists
  the ways to disable it — a skill check `{ dc, skill, rank }` or a
  counteract `{ spell, rank, dc }`, each with its printed `text` — and
  `disableNote` any condition on them. `parts` are the hazard's Hardness/HP/BT,
  one per printed part (a trapdoor and its spouts; an
  environmental hazard may print HP alone), with a `note` for what
  follows the numbers ("per junction"). Strikes, weaknesses,
  resistances and speeds are shaped as a creature's; an ability is a creature's
  ability without a `section`. A complex hazard has a `routine` with its
  actions per round (and their traits, when printed); `reset` and `special` are printed text.
  An ability or the routine may carry an `effect`: the numbers its text
  prints and nothing else — the `damage` it deals (parts shaped as a
  Strike's), the saving throw against it (`save`: type, DC, and `basic` true
  only when "basic" is printed), the `spell` it is (with its rank, when
  printed), or a poison printed in an affliction's form (`affliction`: save,
  maximum duration and stages, shaped as an `affliction` record's). Who is
  hit, where, what an outcome does and every condition stay in the text,
  which is unchanged. `whole` says whether the text adds a rule to these
  fields: `true` when it does not (a rune that deals its damage against a
  basic save), `false` when it does (a slab that also pushes, a curse, death
  at 0 HP). It tells a reader whether it must read the text, not whether a
  game can already play the hazard. A trap's ability may also carry `pit`, the
  pit it drops a creature into: `side` and `depth` in feet. These are the one
  thing here not printed in the ability's own text; they come from the
  hazard's description.
- A `gift` is one of the powers a relic gains as its bearer grows: its
  `aspect` (one of twelve, as the book groups them), its `tier` (minor, major,
  grand) and, when the book prints one, what it `requires` — a relic of a form
  (`relicIs`: worn, weapon) or another gift. Its activations are shaped as an
  item's. The relic itself is an ordinary item; it is not a record type.
- A `vehicle` is a stat block: its `space` (feet long, wide, high), `crew`
  (pilots, crew, rowers), `passengers`, the checks to pilot it (`piloting`: a
  skill or a Lore skill's name, with a DC or a DC range), defences (`ac`,
  `fortitude`, `hardness`, `hp`, `bt`), its `speed` (`mode`: land, fly, swim;
  `feet`; how it moves - wind, rowed, alchemical, magical, pulled, pedaled - and
  a `note` for a speed set by what pulls it), the `collision` damage and DC, and
  special `abilities` shaped as a hazard's.
- A `table` is a rules table the book prints for the GM to read a number from,
  with no creature, item or spell of its own; its `kind` fixes the shape of its
  `rows`. `dc-by-level` (`table.dc-by-level`): the DC for a subject of a level
  0…25 (`rows`: `level`, `dc`) and for a spell of a rank 1…10 (`ranks`: `rank`,
  `dc`). `dc-adjustment` (`table.dc-adjustment`): the six difficulties a DC is
  adjusted by (`difficulty` as a slug, `adjustment`), and on three of them the
  `rarity` (uncommon, rare, unique) that takes that adjustment. `simple-dc`
  (`table.simple-dc`): the DC by the `proficiency` rank a task calls for. Rows
  stand in print order, each key once.
- A creature trait the Creature Identification Skills table lists carries
  `identifiedBy`: the skills that identify a creature with the trait, in print
  order (`trait.beast` → Arcana, Nature). Twenty-one traits carry it; the field
  is the table's and is checked against GM Core, not the trait's own book.
- A `family` is a group of creatures the Monster Core chapters name: `members`
  are the creatures of this dataset that belong to it (the validator compares
  the membership both ways, each end against the other), `parent` is the family
  group whose page names it (a group is a family record itself and may have no
  members), `adjustments` are the transformations printed on its page, `rules`
  is printed mechanics with no record type of its own (a table of Warpwaves,
  the general rule for Draconic Spellcasters) and `notes` are printed advice to
  the GM. A family carries no lore: its AoN description and its asides of
  customs, lairs and treasures are Reserved Material the engine does not need,
  so the record has no `text` at all.
- A `creature` may carry `family` — the one family it belongs to.
- An `adjustment` is a transformation of a creature the Monster Core prints as
  a template: who it `appliesTo` (living creatures, a family, named creatures,
  holders of printed traits, a minimum level, spellcasters only, or only on top
  of another adjustment), a `level` change, the operations over the base
  creature's statistics (`modify` shifts, `hp`, `attributes` replacements, a
  `size` step, traits, immunities, resistances, weaknesses, speeds, added or
  removed abilities, Strikes, spell blocks, skills, `rescale`) and `options` —
  a printed choice — plus `caveats`: every printed sentence the operations
  cannot express, in print order, which the engine shows to the player or the
  GM instead of applying.
- A level-dependent number in an adjustment is a `levelValue`, never prose
  only: an integer, a reference to a scale record's tier (`{ scale, tier }`,
  where a printed "a moderate or high" is a two-tier pair the user picks
  from and a printed shift travels in `delta`), a value per level
  (`{ byLevel: [...] }`, each value holding from its level upward), a
  fraction of the level (`{ ofLevel, round?, min? }`) or a repeating die
  (`{ dice, per, base? }`). `level` says which level counts — `"base"`
  where the tables count the starting creature ("starting level"), `"new"`
  by default.
- A `scale` is one of GM Core's creature-building tables: its `tiers` (the
  five statistics tiers, or `unlimited`/`limited` for area damage, or none
  for a single-value table) and one `rows` entry per level −1 … 24, no gaps;
  a cell is an integer, a `{ min, max }` range, a `{ dice, average }` damage
  expression, a Spell DC table's `{ dc, attack }` pair, or nothing where the
  book prints "—".
  A `scale` is not a `table`: its cells are what an adjustment computes from (a `levelValue`
  names a tier, `rescale` reads one), where a `table` is read by the GM.
- The `rescale` contract: for each stat it lists, take the creature's value at
  its base level, find the tier whose cell is nearest (a range counts as its
  midpoint; a tie goes to the higher tier), and replace the value with that
  tier's cell at the new level (a range → its midpoint, rounded down).
  Strikes: the attack bonus comes from `scale.strike-attack` and the damage
  from `scale.strike-damage` — the expression, keeping the damage type. HP:
  the tier's range midpoint, rounded down. A stat with no scale (a speed, a
  resistance) is left alone.

## Versioning

- patch: text fixes, typos, page numbers
- minor: new records, new optional schema fields
- major: renamed or removed ids, new required fields, markup changes — named
  in the changelog; a file in `migrations/` once the dataset has consumers
  outside this project

## Licensing

Data: ORC License, see `LICENSE-DATA`. Schemas, validator and tools: MIT, see
`LICENSE-CODE`. This project is not affiliated with or endorsed by Paizo Inc.

## Contributing

See `CONTRIBUTING.md`. Every pull request is validated by CI; you do not need
a local toolchain to fix a typo.
