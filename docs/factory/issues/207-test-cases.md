# Issue 207 — capitals, names and place records test cases

**This file is the source of truth for issue 207's tests and rules.** The test-writer turns block C
into GoogleTest cases. Where a test, a rule `comment`, a grammar file, a dictionary record, an ADR or
another test-cases file disagrees with this file on a row named here, this file wins and the other is
corrected to match. Rows of `181-test-cases.md` (N16, N53), `182-test-cases.md` (P04),
`195-test-cases.md` (D03), `198-test-cases.md` (R04) and `199-test-cases.md` (K09) change here.

No `expected` value in this file came from running the engine. Each one comes from the owner's
rulings in the issue file, the archive corpus `data/languages/eng/corpus/ugoa1.yaml`, ADR 0025, the
owner's word rulings (ADR 0023: `motor`), or a rule-author draft for the owner to review.

The rule-author compiled a scratch probe outside the repo. It set no expected value. The "Today" part
of a note is the output of the engine as `HEAD` holds it.

Every row that makes a claim about English or Afrikaans is `review: pending`. The owner has not ticked
these rows. A row that makes no language claim is `review: n/a`.

## Owner rulings, 2026-11-05

- **The lower-case test: option 1.** A lower-case form that is noun-only with `priority` 0 on every entry
  counts as no word. `john` is 0 on every entry, so `John` has no record and shows bare, and A13 passes as
  `John en Mary`, `ok`. `car` is 17, so `Car` gives `motor`. The rule needs no person list.
- **The accepted cost.** 65,129 of the 68,782 noun-only single-token headwords stay bare at the start of a
  sentence, as today. 475 of those 65,129 also have an exact-case record, which stands as it does today,
  so `Comrade` shows `⟦Comrade⟧`. The other 64,654 show bare, so `Dad` shows `Dad` with exit 0.
- **`New York`: quest 217 owns it.** This file pins no output for it, and no row takes it. ADR 0030 states
  what the input prints until then, as a known result and not a ruling.
- **`Einstein`: accepted, marked.** A person with a record shows marked. C25 stands.
- **`HELP`: first character only, accepted.** C08 stands.
- **The tie stays.** A tie goes to the lower-case form. That is the rule-author's reading, and the owner
  confirmed it on 2026-11-05.
- **`March`, `May` and `August` get a raised `priority`,** so the exact form wins with no engine branch.
  The values are under "Data the implementer adds".
- **`God`: a new record with the quoted UW `"God"` and `priority` 9.** The owner chose option 2 of B3. `God`
  gives `God`, `ok`, and `a book about God` gives `'n boek oor God`, `ok`.
- **The full fix for verifier finding A stays in this quest,** with its costs accepted. D6 and ADR 0030
  state both.
- **`March on` reads the month.** A sentence that starts with the verb gives the month. The owner accepted
  this cost. C83 states it.
- **`Mr. Holly` and `Mr. Penny`: a known cost.** Any full stop counts as a sentence end. The owner accepted
  this in this quest, and a new side quest addresses it. ADR 0030 states it. No row pins it.

## B3 closed: `God`

The owner ruled that the `God` record gets a raised `priority`, and no bare `God` record exists. So the owner
chose between three options on 2026-11-05. No blocker stands in this file.

| Option | Result | Outcome |
|---|---|---|
| 2. A new `God` record with the quoted UW `"God"`, `priority` 9. | `God`, `ok`; `'n boek oor God`, `ok` | **Chosen.** It is the first record in the store with a quoted UW. |
| 1. No record, and `god`'s six entries lowered from 8 to 0, so it counts as no word. | The same outputs | Lost. It lowers six archive records where the ruling raises one word, and `God` would hold no record. |
| 3. A new `God` record with `god`'s UW `109505418`, `priority` 9. | `⟦God⟧`, `partial` | Lost. It gives a mark, not the output the owner names. Afr has no record for that UW. |

Lower-case `god` must still give `beeld`, and it does. `god` has no capital, so it takes no capital path. A
lookup is case-sensitive, so it reads the six `god` entries and never the `God` record. C93 pins this.

## Decisions

Each one settles a point the issue, SPEC.md or an ADR leaves open. Each is an ADR candidate, and
ADR 0030 records D1 to D3.

- **D1. The order of the two lookups, and the end of the hard-coded `"I"`.** A sentence-initial capital
  reads the lower-case form first. The owner's test then removes a form that counts as no word. The exact
  form wins only when its best `priority` is strictly higher. `A` is 0 against `a` at 255, so the article
  wins. `i` is noun-only at 0, so it counts as no word and the `I` records stand. No branch names `I`, which
  SPEC §1 asks for. Of 832 capitalised single-token headwords with a lower-case partner, 475 keep the exact
  form under the owner's test. 6 keep it on priority: `Dot`, `Grass`, `Greens`, `Media`, `X-ray` and `X-rays`.
  The other 351 take the lower-case form: 65 on priority and 286 on a tie. The tie is the rule-author's
  reading of "the lower-case word must win", and the owner confirmed it on 2026-11-05. Raising a record's
  `priority` is how a word leaves the tie.
- **D2. Only the first character folds.** `HELP` reads `hELP`, finds nothing and is a name, so it shows
  `HELP`, `ok`. A full fold would turn `US` into `us` and `WHO` into `who`. `IT` keeps its exact record the
  same way: `iT` has none. The owner accepted this on 2026-11-05.
- **D3. A determiner stays on a name.** `the Car` gives `die Car`, and today's `Car` drops a source word
  with status `ok`. ADR 0025 rejects that loss. `afr-gen-35` and `afr-gen-36` widen to `{N|^LEX}`, the
  shape issue 182 gave `afr-gen-4`. The widening reaches a node with no target entry, so N53 becomes
  `'n ⟦box⟧`.
- **D4. `Geneva` is `POS: PPN`.** The tagset defines PPN as a proper noun, and rule 182 gives a name
  literal the same value. So `eng-ana-183` reads one value, and `book Geneva` keeps ADR 0025's output.
  `Paris` stays `POS: NOU`, as the archive holds it, so `book Paris` takes rule 10. No row pins that.
- **D5. A mark shows the word as typed.** `Slumbrous` gives `⟦Slumbrous⟧`, as T106 of `27-test-cases.md`
  says, and ADR 0025 says "source surface". The candidate's surface is the lower-case form, because
  `eng-dis-6` reads `[all]`. So the source surface list keeps the token, and the two can differ.

- **D6. A preposition does not vanish.** ADR 0030 gives the cause and the fix. A full stop gets `PUT`, so
  `eng-ana-15` fires. `afr-gen-237` and `afr-gen-238` write a head-less `about`. `eng-dis-12` and `eng-dis-13` keep the old
  reading where no phrase can form. A preposition that stays live is marked.
- **D7. The raised values are the smallest that win.** `March` goes from 6 to 7, because `march` is 6. `May`
  and `August` go from 0 to 1, because `may` and `august` are 0. `God` is 9, because `god` is 8. A small value
  changes the least elsewhere: ADR 0023's lexical choice is the only other reader of `priority`.

## Data the implementer adds

No store file is added, so SPEC §3.3 does not change. The `Geneva` record, `eng-dis-11`, the `eng-ana-183`
widening and `afr-gen-35` and `afr-gen-36` are in the tree. The items under "Added on 2026-11-05" are not.
Run `python -m tools.importer.meta` after the change, because the eng and afr counts move.

`data/languages/eng/dictionary/g.yaml`, directly before the first `Geneva gown` record:

```yaml
- headword: Geneva
  id: 900002
  uw: "500004419"
  features: {LEMMA: Geneva, BF: Geneva, LEX: N, POS: PPN, LST: WRD, NUM: SNGT, PAR: M0, FRA: Y0, ABN: CCT, ANI: NANM, SEM: PLC}
  lang: eng
  frequency: 1
  priority: 0
  source: {archive_path: original, line: "issue 207, owner ruling 2026-11-04; UW from exports/corpus/ugoa1/export_corpus.php__project_ugoa1_lang_en_unl_ucl line 128; features adapted from the Paris record, p.yaml line 4690, with POS=PPN and SEM=PLC"}
```

`data/languages/eng/grammar/disambiguation.yaml`, appended:

```yaml
- id: "11"
  kind: disambiguation
  lhs: "([about],^POS=PRE)(N,#PREFERRED)"
  rhs: "0"
  conditions: []
  comment: "Strikes every reading of about but the preposition when a noun follows, as in A09 about Geneva; the noun keeps its readings"
  source: {archive_path: original, line: "issue 207; adapted from exports/ger/49.dgrammar.txt line 14 and wiki/D-rule.wikitext line 155, in the shape of eng-dis-3 and eng-dis-7"}
```

`eng-dis-4` loses A09 to rule 11. Its comment changes to "as in about Brisbane".

`data/languages/eng/grammar/analysis.yaml`, record `183`:

```yaml
  lhs: "(N,^TEMP,^POS=PPN,%x)(NB,{TEMP|POS=PPN},%y)({XP,^D,^J|PUT|STAIL|CTAIL},%right)"
  source: {archive_path: original, line: "issue 199, widened in issue 207 to a record with POS=PPN; adapted from grammars/eng_unl_tgrammar.txt line 46 (rule 10) with head and adjunct swapped for a name"}
```

`data/languages/afr/grammar/generation.yaml`, records `35` and `36`, edited in place per ADR 0020:

```yaml
- id: "35"
  lhs: "(%x,{N|^LEX},@def)"
  comment: "book.@def > NS(boek,die), also for a name or a UW with no afr entry: Car.@def > NS(Car,die)"
  source: {archive_path: original, line: "issue 207; adapted from exports/afr/47.tgrammar.txt line 41 (rule 35): the word may also carry no LEX, in the shape of afr-gen-4"}
- id: "36"
  lhs: "(%x,{N|^LEX},@indef)"
  comment: "book.@indef > NS(boek,'n), also for a name or a UW with no afr entry: Car.@indef > NS(Car,'n)"
  source: {archive_path: original, line: "issue 207; adapted from exports/afr/47.tgrammar.txt line 42 (rule 36): the word may also carry no LEX, in the shape of afr-gen-4"}
```

Both `basic.yaml` copies: row A09 loses `deferred: 207` and adds `eng-dis-11` to `rules`.

### Added on 2026-11-05

`data/languages/eng/grammar/disambiguation.yaml`, directly before record `11`, because file order is run
order. Each strikes the preposition, so `eng-dis-11` then leaves the first remaining reading:

```yaml
- id: "12"
  kind: disambiguation
  lhs: "([about],POS=PRE)(U,#PREFERRED)"
  rhs: "0"
  conditions: []
  comment: "Strikes the preposition readings of about before a cardinal, as in about five books; no rule builds a phrase from a cardinal and a noun, so the preposition would vanish"
  source: {archive_path: original, line: "issue 207; no archive D-rule reads this; in the shape of eng-dis-6, with the strike reversed"}
- id: "13"
  kind: disambiguation
  lhs: "([about],POS=PRE)(N,#PREFERRED)([and])"
  rhs: "0"
  conditions: []
  comment: "Strikes the preposition readings of about before a noun and and, as in about cars and books; until quest 201 builds a coordination under a preposition, the and would vanish"
  source: {archive_path: original, line: "issue 207; no archive D-rule reads this; in the shape of eng-dis-6, with the strike reversed"}
```

`data/languages/afr/grammar/generation.yaml`, record `4`, one change, so a placed word does not fire `237`
or `238`:

```yaml
  rhs: "NA(%x;PC([oor],LEX=P,POS=PRE;%y,-@about,-CAS,+CAS=OBL))"
```

The same file, directly after record `36`:

```yaml
- id: "237"
  kind: generation
  lhs: "(%x,{N|^LEX},@about)"
  rhs: "(NS(%x,-@about;%y,[oor],+LEX=P,+POS=PRE),+LEX=N)"
  conditions: []
  comment: "A noun or a name that keeps @about with no head takes oor before it: cars.@about > NS(motors,oor), oor motors"
  source: {archive_path: original, line: "issue 207; no archive rule writes a head-less @about; in the shape of afr-gen-35, exports/afr/47.tgrammar.txt line 41"}
- id: "238"
  kind: generation
  lhs: "(%x,@about)"
  rhs: "(NS(%x,-@about;%y,[oor],+LEX=P,+POS=PRE),+LEX=%x)"
  conditions: []
  comment: "Any other word that keeps @about with no head takes oor before it and keeps its own LEX, so afr-gen-4 does not fire a second oor: old.@about > NS(ou,oor), oor ou"
  source: {archive_path: original, line: "issue 207; no archive rule writes a head-less @about; in the shape of afr-gen-35, exports/afr/47.tgrammar.txt line 41"}
```

`data/languages/eng/dictionary/`, six records edited in place, `priority` and `source` only. ADR 0030 gives
the reason for the marking.

| Record | `priority` | `source` becomes `{archive_path: original, line: "..."}` |
|---|---|---|
| `m.yaml:6770` `March` | 6 to 7 | `issue 207, owner ruling 2026-11-05: priority 6 raised to 7 so the exact form wins at the start of a sentence; adapted from exports/eng/en_gen_u_c_ucl/en_gen_u_c_ucl_2.txt line 6375` |
| `m.yaml:6778` `March` | 6 to 7 | The same, `exports/eng/en_ana_u_c_ucl/en_ana_u_c_ucl_2.txt line 58874` |
| `m.yaml:9642` `May` | 0 to 1 | The same with 0 raised to 1, `exports/eng/en_gen_u_c_ucl/en_gen_u_c_ucl_2.txt line 7225` |
| `m.yaml:9650` `May` | 0 to 1 | The same with 0 raised to 1, `exports/eng/en_ana_u_c_ucl/en_ana_u_c_ucl_2.txt line 60432` |
| `a.yaml:36538` `August` | 0 to 1 | The same with 0 raised to 1, `exports/eng/en_gen_u_c_ucl/en_gen_u_c_ucl_1.txt line 42936` |
| `a.yaml:36546` `August` | 0 to 1 | The same with 0 raised to 1, `exports/eng/en_ana_u_c_ucl/en_ana_u_c_ucl_1.txt line 48247` |

`data/languages/eng/dictionary/g.yaml`, a new record, directly before the first `God knows how` record:

```yaml
- headword: God
  id: 900003
  uw: "\"God\""
  features: {LEMMA: God, BF: God, LEX: N, POS: PPN, LST: WRD, NUM: SNGT, PAR: M0, FRA: Y0, ABN: CCT, ALY: ALI, ANI: ANM, SEM: HUM}
  lang: eng
  frequency: 1
  priority: 9
  source: {archive_path: original, line: "issue 207, owner ruling 2026-11-05, option 2: a record whose UW is a quoted name, the first in the store; priority 9 beats god at 8, so the exact form wins; no archive line, adapted from the Geneva record in this shard"}
```

### The validator on this data

`validate_store` ran on a scratch overlay of both stores, built from the text in this file, on 2026-11-05: the
`God` record, the six `priority` edits, `eng-dis-12`, `eng-dis-13`, `afr-gen-4`, `afr-gen-237` and `afr-gen-238`.
It reports 0 schema, feature-value, UW and rule-reference errors in `eng` and in `afr`. It accepts the quoted UW.

- The check is proven. The same record with a control byte in its UW, a number as its UW, `POS: ZZZ` or no
  `source` each fails, and a rule with no `source` or a wrong `kind` fails.
- The UW test is only "printable ASCII". It says nothing about what a quoted UW means. The engine test C84 does.
- The validator does not parse a rule's `lhs` or `rhs`. The probe's engine run is the only proof of those.
- `eng-dis-12`, `eng-dis-13`, `afr-gen-237` and `afr-gen-238` each add a coverage warning, as no `tests/` row names
  them. A warning is no failure (SPEC §3.3).
- The overlay kept the old `meta.yaml` and still passed, so the validator does not compare the counts. Run
  `python -m tools.importer.meta` by hand.

## Engine notes for the implementer

No public API changes, so this issue adds no stub. The work sits in `engine/src/engine.cpp`.

- The candidate surface is the lower-case form when that form wins. `eng-dis-6` reads `[all]`, and
  `All the books` fails without it. C02 goes red if the surface stays `All`.
- A later capital consults its exact form only. It takes no lower-case lookup.
- `is_noun` stays and narrows. A lower-case form counts as no word when every entry is `POS=NOU` and every
  entry has `priority` 0.
- A punctuation token's candidate carries a bare `PUT` feature, in the no-entry branch of `build_positions`.
  `eng-ana-15` lists `PUT` in its third slot, and today the mark holds no feature.
- A token whose forest node stays live with `LEX=P` and no UW is marked `⟦token⟧`, in the mark loop of
  `translate`. Such a node has no graph node, so without the mark the word vanishes.
- `leading_code_point` refuses an overlong form, a surrogate and a value above U+10FFFF. Today `E0 81 81`
  decodes to `A`, finds the article and prints nothing with exit 0.
- `TEMP` stays on the name literal and only there (`engine.cpp:129`; the issue says 127). A record never
  carries it. C50 and C51 pin both sides.

## Block C

Status follows the output after a comma. `same as` compares `text`, `unl` and `status` with the second
input's result.

### F2's inputs, every one in the issue's table

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C01 | `A book` | `'n boek`, `ok` | eng-afr | neutral | eng-ana-12, afr-gen-36 | review: pending. Owner, issue. Today `boek van A`. Fires D1: `a` at 255 beats `A` at 0. |
| C02 | `All the books` | `al die boeke`, `ok` | eng-afr | neutral | eng-dis-6 | review: pending. A06's text. Today `finaal boeke`, because `eng-dis-6` reads `[all]` and the surface is `All`. |
| C03 | `Car` | `motor`, `ok` | eng-afr | neutral | — | review: pending. Owner, issue; ADR 0023. Today `Car`. |
| C04 | `Cars` | `motors`, `ok` | eng-afr | neutral | — | review: pending. Issue: "`cars` gives motors". Today `Cars`. |
| C05 | `Children` | same as `children` | eng-afr | neutral | — | review: pending. The owner's word is `kinders`. `children` gives `kind` today, and quest 209 owns that plural, so this row compares and names no text. Today `Children`. |
| C06 | `The Book` | `die Book`, `ok` | eng-afr | neutral | eng-ana-12, afr-gen-35 | review: pending. D3. `Book` has no record, so it is a name. Today `Book`. |
| C07 | `the Car` | `die Car`, `ok` | eng-afr | neutral | eng-ana-12, afr-gen-35 | review: pending. D3. A later capital takes no lower-case lookup, so it is not `die motor`. Today `Car`. |
| C08 | `HELP` | `HELP`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. D2. Owner ruled 2026-11-05: first character only. Today the same. |
| C09 | `Xyzzy` | `Xyzzy`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. A capital with no record is a name. Today the same. |
| C10 | `xyzzy` | `⟦xyzzy⟧`, `partial` | eng-afr | neutral | — | review: pending. Lower case takes no name path. Must not fire `eng-ana-182`. |
| C11 | `Émile` | `Émile`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. Owner: a person's name stays bare, and `É` is `Lu`. Node `"Émile"`. Today `⟦Émile⟧`, exit 2. |

### Places and people: the owner's rulings

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C12 | `a book about Geneva` | `'n boek oor ⟦Geneva⟧`, `partial` | eng-afr | neutral | eng-dis-11, eng-ana-12, eng-ana-15, afr-gen-4, afr-gen-36 | review: pending. A09. Nodes `102870092.@indef`, then UW `500004419`. `cnt(0,1)`, corpus line 128. The test checks the second node's UW only, because the engine adds `@about`. Must not fire `eng-ana-182`, `eng-dis-4`. Today `'n boek oor Geneva`. |
| C13 | `Geneva` | `⟦Geneva⟧`, `partial` | eng-afr | neutral | — | review: pending. No `geneva` exists, so the exact record stands. Today `Geneva`. |
| C14 | `Paris` | `⟦Paris⟧`, `partial` | eng-afr | neutral | — | review: pending. Issue's evidence. Node `112469372`. Today the same. |
| C15 | `a book about Paris` | `'n boek oor ⟦Paris⟧`, `partial` | eng-afr | neutral | eng-dis-11, afr-gen-4 | review: pending. Issue's evidence: a later capital consults the dictionary. Node `112469372`. Today `'n boek oor Paris`. |
| C16 | `a book about Brisbane` | `'n boek oor Brisbane`, `ok` | eng-afr | neutral | eng-dis-4, eng-ana-182, afr-gen-4 | review: pending. The issue's Brisbane row. Node `"Brisbane"`. Must not fire `eng-dis-11`. Today the same. |
| C17 | `Brisbane` | `Brisbane`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. Must not fire `afr-gen-35`, `afr-gen-36`. |
| C18 | `a book about John` | `'n boek oor John`, `ok` | eng-afr | neutral | eng-dis-4, eng-ana-182 | review: pending. A later `John` has no exact record, so it is a name. The lower-case form is not read. |
| C19 | `Mary and John` | `Mary en John`, `ok` | eng-afr | neutral | eng-ana-18, afr-gen-33 | review: pending. Same words as A13, with `John` later in the sentence. Today the same. |
| C20 | `John and Mary` | `John en Mary`, `ok` | eng-afr | neutral | eng-ana-18, afr-gen-33 | review: confirmed on A13. Owner's lower-case test: `john` counts as no word, so `John` is a name. Nodes `"John"`, `"Mary"`. Today the same. |
| C21 | `John` | `John`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. Owner's lower-case test. Must not read `kleinhuisie`. Today the same. |
| C22 | `the beautiful book about the city of Paris without pictures and photos on the table` | Holds UW `112469372`, holds no node `"Paris"`, text holds `⟦Paris⟧`, `partial` | eng-afr | neutral | — | review: pending. A15's name node, per ADR 0030 and issue 201. A15 keeps `deferred: 215`, and quests 201 and 215 own the rest of its text. Today a bare `Paris`, `ok`. |
| C23 | `a book about Lyon` | `'n boek oor Lyon`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. The accepted cost: an old-world place with no record shows bare until it has one. |
| C24 | `a book about Shakespeare` | `'n boek oor Shakespeare`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. The corpus gives him UW `500009156`, and the store holds no record. So the store decides, not the corpus. |
| C25 | `a book about Einstein` | `'n boek oor ⟦Einstein⟧`, `partial` | eng-afr | neutral | eng-dis-11, afr-gen-4 | review: pending. Owner ruled 2026-11-05: accepted, marked. A person with a record, `e.yaml:3426`, shows marked. Today bare. |
| C27 | `a book about Émile` | `'n boek oor Émile`, `ok` | eng-afr | neutral | eng-dis-4, afr-gen-4 | review: pending. A later non-ASCII capital. Today `'n boek ⟦Émile⟧`. |
| C28 | `a book about Áine` | `'n boek oor ⟦Áine⟧`, `partial` | eng-afr | neutral | eng-dis-11, afr-gen-4 | review: pending. A non-ASCII capital with a record, UW `115669073`, stays a record. Must not produce a node `"Áine"`. |

C26 is retired. Quest 217 owns `a book about New York`, so this quest pins no output for it.

### The capital test and the lookup order

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C29 | `Comrade` | `⟦Comrade⟧`, `partial` | eng-afr | neutral | — | review: pending. `comrade` counts as no word, so the exact record stands, UW `109951524`. Must not produce a quoted node. Today the same. |
| C30 | `I` | No node with a quoted UW; `partial` | eng-afr | neutral | — | review: pending. D1. `i` counts as no word, so the `I` records stand. This row names no text. The first reading today is the noun `106832033`, so the text is `⟦I⟧` and not `ek`, and the row must not pin that as right. |
| C31 | Every file under `engine/src` | No string literal `"I"` | n/a | n/a | — | review: n/a. Source scan, in the form of N63. SPEC §1. |
| C32 | `New book` | same as `new book` | eng-afr | neutral | — | review: pending. D1's tie: 44 against 44. |
| C54 | `Media` | Node UW `115668874`, `media`, `ok` | eng-afr | neutral | — | review: pending. D1. The exact form wins on priority: 8 against 6. Must not read `media`'s plural node. Today the lower-case form is not read, so the same node. |
| C33 | `A book. A car.` | same as `a book. a car.` | eng-afr | neutral | eng-ana-12 | review: pending. The second `A` follows `.`. Today `A boek A motor`. |
| C34 | `book A` | Second node's UW is `113637376`, no quoted UW | eng-afr | neutral | — | review: n/a. A later capital with a record takes it, so `A` the noun stands here. Today `"A"`. |
| C35 | `Slumbrous` | `⟦Slumbrous⟧`, `partial` | eng-afr | neutral | — | review: pending. D5. Runtime tables. Agrees with T106 of `27-test-cases.md`. |
| C36 | `Ωmega` | `Ωmega`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. U+03A9 is `Lu`, SPEC §3.5's test, past Latin-1. Today `⟦Ωmega⟧`. |
| C37 | `ǅx` | `⟦ǅx⟧`, `partial` | eng-afr | neutral | — | review: n/a. U+01C5 is `Lt`, not `Lu`, so it is no capital. Today the same. |
| C38 | `émile` | `⟦émile⟧`, `partial` | eng-afr | neutral | — | review: pending. `Ll` takes no name path. |
| C39 | The single byte `0xC3` | `⟦` + the byte + `⟧`, `partial` | eng-afr | neutral | — | review: n/a. A cut UTF-8 sequence is no capital, and the decoder reads no byte past the token. Today the same. |
| C55 | The bytes `E0 81 81` | `⟦` + the bytes + `⟧`, `partial` | eng-afr | neutral | — | review: n/a. An overlong form of `A` is malformed, so it is no capital and takes no lower-case lookup. Must not fire `afr-gen-36`. |
| C56 | The bytes `F0 80 81 81` | `⟦` + the bytes + `⟧`, `partial` | eng-afr | neutral | — | review: n/a. The same, in four bytes. |
| C57 | The bytes `ED A0 80` | `⟦` + the bytes + `⟧`, `partial` | eng-afr | neutral | — | review: n/a. A surrogate is malformed. |

### The drafted rules: one row that fires, one that must not

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C40 | `a book about cars` | `'n boek oor motors`, `ok` | eng-afr | neutral | eng-dis-11, afr-gen-4 | review: pending. Fires `eng-dis-11` on an ordinary noun. Today `'n boek om motors`, so this rule also mends a plain sentence. |
| C41 | `a book about the car` | `'n boek oor die motor`, `ok` | eng-afr | neutral | eng-dis-3 | review: pending. Must not fire `eng-dis-11`. |
| C42 | `a book about` | Fired ids hold no `11` | eng-afr | neutral | — | review: n/a. Nothing follows `about`, so `eng-dis-11` is silent. |
| C43 | `a book about Geneva`, disambiguation only | Position 2 holds only the preposition; fired ids `10`, `11`, in order | eng-afr | neutral | eng-dis-10, eng-dis-11 | review: n/a. Replaces D03's input. Today D03 asserts `4`, `10`. |
| C44 | `a book about Brisbane`, disambiguation only | Position 2 holds only the preposition; position 3 has no features; fired ids `4`, `10` | eng-afr | neutral | eng-dis-4, eng-dis-10 | review: n/a. D03 moves here, unchanged in its assertions. |
| C45 | `book Geneva` | `boek ⟦Geneva⟧`, `partial` | eng-afr | neutral | eng-ana-183 | review: pending. ADR 0025's row. Nodes `102870092`, `500004419`; `mod(0,1)`. Fires 183, must not fire 10 or 182. |
| C46 | `glass mug` | Fired ids hold `10` and no `183` | eng-afr | neutral | eng-ana-10 | review: n/a. A common noun is no name. |
| C47 | `book xyzzy` | `boek ⟦xyzzy⟧`, `partial` | eng-afr | neutral | — | review: pending. N17, unchanged. Must not fire 183. |
| C48 | `a Car` | `'n Car`, `ok` | eng-afr | neutral | afr-gen-36 | review: pending. D3. Today `Car`. |
| C49 | Graph `100135148.@indef`, surfaces `box` | `'n ⟦box⟧`, `partial` | eng-afr | neutral | afr-gen-36 | review: pending. N53 changes under D3. Today `⟦box⟧`. |
| C50 | `book Brisbane` | Fired ids hold `182` once and `183` once | eng-afr | neutral | eng-ana-182, eng-ana-183 | review: n/a. F10.2: a name literal carries `TEMP`. |
| C51 | `book Geneva` | Fired ids hold no `182` | eng-afr | neutral | — | review: n/a. F10.2: a record carries no `TEMP`. |
| C52 | `lookup("Geneva")`, eng store | One entry, UW `500004419`, `POS: PPN`, `SEM: PLC` | n/a | n/a | — | review: n/a. The record. Replaces the assertion in `RealFixedSetWordWithNoDictionaryEntryIsUnresolved`. |
| C53 | `lookup("Brisbane")`, eng store | No entry | n/a | n/a | — | review: n/a. That test moves here. |

### A preposition does not vanish

Where the `expected` cell says "asserted", the correct Afrikaans is not reachable in this quest. The note
says which quest owns it. The test asserts only the stated part, and pins no wrong word as right.

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C70 | `a book about cars.` | `'n boek oor motors`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-4 | review: pending. Verifier A. `.` carries `PUT`, so `eng-ana-15` fires. Before this fix `'n boek motors`, exit 0. |
| C71 | `many books about cars.` | `talle boeke oor motors`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-4 | review: pending. Verifier A. Before this fix `talle boeke motors`. |
| C72 | `about cars` | `oor motors`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-237 | review: pending. Verifier A. Fires `afr-gen-237`. Before this fix `motors`. |
| C73 | `about five books` | Asserted: text ends `vyf boeke` and is not `vyf boeke`, `ok` | eng-afr | neutral | eng-dis-12 | review: pending. Verifier A. Fires `eng-dis-12`. Correct Afrikaans is `ongeveer vyf boeke`. `five books` builds no phrase today in any sentence, so a quest for cardinals owns this. HEAD gives `om vyf boeke`. |
| C74 | `a book about five cars` | Asserted: text starts `'n boek`, ends `vyf motors`, and holds a word between them, `ok` | eng-afr | neutral | eng-dis-12 | review: pending. Verifier A. Correct Afrikaans is `'n boek oor vyf motors`. The same quest owns it. |
| C75 | `a book about cars and books` | Asserted: text holds a word between `'n boek` and `motors`, holds `motors en boeke`, `ok` | eng-afr | neutral | eng-dis-13 | review: pending. Verifier A. Fires `eng-dis-13`. Correct Afrikaans is `'n boek oor motors en boeke`. Quest 201 builds a coordination under a preposition, the shape of A15's `and:01`. Before this fix `en` vanished. |
| C76 | `a book about Brisbane.` | `'n boek oor Brisbane`, `ok` | eng-afr | neutral | eng-dis-4, eng-ana-15, afr-gen-4 | review: pending. Verifier A. HEAD gives `'n boek Brisbane`, so the fault is older than `eng-dis-11`. |
| C77 | `a book about Geneva.` | `'n boek oor ⟦Geneva⟧`, `partial` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-4 | review: pending. A09 with a full stop. |
| C78 | `a book in a box.` | `'n boek in 'n boks`, `ok` | eng-afr | neutral | eng-dis-1, eng-dis-5, eng-ana-15, afr-gen-234 | review: pending. A07's text with a full stop. HEAD gives `'n boek 'n boks`. |
| C79 | `about the car` | `oor die motor`, `ok` | eng-afr | neutral | eng-dis-3, eng-ana-15, afr-gen-35, afr-gen-237 | review: pending. HEAD gives `die motor`. |
| C86 | `about Geneva` | `oor ⟦Geneva⟧`, `partial` | eng-afr | neutral | eng-dis-11, afr-gen-237 | review: pending. Head-less, and a word afr lacks. |
| C90 | `about old` | `oor ou`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-238 | review: pending. Fires `afr-gen-238`. Must not fire `afr-gen-237`. Before this fix `ou`, exit 0. |
| C91 | `a book about old books` | `'n boek oor ou boeke`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-4 | review: pending. `oor` once. Must not fire `afr-gen-238`. |
| C92 | `about Brisbane` | `oor Brisbane`, `ok` | eng-afr | neutral | eng-dis-4, afr-gen-237 | review: pending. Fires `afr-gen-237` on a name. Must not fire `afr-gen-238`. HEAD gives `Brisbane`. |
| C87 | `a book about few` | Text holds `⟦about⟧`, `partial` | eng-afr | neutral | — | review: n/a. `few` has a noun reading, so `eng-dis-11` fires, and no phrase forms. The live preposition is marked. Before this fix `'n boek`, exit 0. |
| C88 | `a book about cars` | Text holds `oor` exactly once | eng-afr | neutral | eng-dis-11, afr-gen-4 | review: n/a. Must not fire `afr-gen-237`, `afr-gen-238`, `eng-dis-12`, `eng-dis-13`. |
| C89 | `a book about the car` | No `⟦`, `ok` | eng-afr | neutral | eng-dis-3 | review: n/a. A preposition that `eng-ana-15` takes is not marked. |

### The owner's records and the months

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C80 | `March` | `Maart`, `ok` | eng-afr | neutral | — | review: pending. Owner 2026-11-05. Node `115210870`. `March` at 7 beats `march` at 6. The verifier saw `loop` before the raise. |
| C81 | `May` | `Mei`, `ok` | eng-afr | neutral | — | review: pending. Owner 2026-11-05. Node `115211484`. `May` at 1 beats `may` at 0. The verifier saw `⟦May⟧` before the raise. |
| C82 | `August` | Node `115212455`, `ok` | eng-afr | neutral | — | review: pending. Owner 2026-11-05. The exact form wins. The text today is `Aug`, and that is a defect: afr holds `Aug`, `LST: ABB`, and `Augustus`, both at `priority` 0, and ADR 0023's tie takes the first in store order. Correct Afrikaans is `Augustus`. This row names no text, so it does not pin `Aug`. |
| C83 | `March on` | First node `115210870`, text starts `Maart` | eng-afr | neutral | — | review: pending. The owner accepted this cost: a sentence that starts with the verb reads the month. The row pins the month and nothing about `on`. |
| C84 | `God` | `God`, `ok` | eng-afr | neutral | — | review: pending. Owner 2026-11-05, option 2. Node `"God"`. `God` at 9 beats `god` at 8. Must not fire `eng-ana-182`: the record carries no `TEMP`. Today `beeld`. |
| C93 | `god` | `beeld`, `ok` | eng-afr | neutral | — | review: pending. Owner 2026-11-05. Lower case takes no capital path and never reads the `God` record. Node `103560161`. Today the same. |
| C94 | `a book about God` | `'n boek oor God`, `ok` | eng-afr | neutral | eng-dis-11, eng-ana-15, afr-gen-4 | review: pending. Owner 2026-11-05. A later capital reads its exact record. Second node `"God"`. Must not fire `eng-ana-182`. Today the same text, through rule 182. |
| C95 | `lookup("God")`, eng store | One entry, UW `"God"` with its quotes, `priority` 9 | n/a | n/a | — | review: n/a. The record, and the reader's handling of `\"`. |
| C85 | `march` | `loop`, `ok` | eng-afr | neutral | — | review: pending. Lower case takes no capital path, so the raise does not touch it. |

### The owner's lower-case test

| id | input | expected | direction | register | rule ids | note |
|---|---|---|---|---|---|---|
| C60 | `Peter` | `Peter`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. `peter` is noun-only at `priority` 0, so it counts as no word. Today the same. |
| C61 | `Dad` | `Dad`, `ok` | eng-afr | neutral | eng-ana-182 | review: pending. The accepted cost: `dad` is noun-only at `priority` 0. Today the same. |
| C62 | `Teacher` | `⟦Teacher⟧`, `partial` | eng-afr | neutral | — | review: pending. Must not fire `eng-ana-182`. `teacher` is noun-only at `priority` 12, so it is a word. Afr has no record for UW `105854812`, so it shows marked, as typed under D5. Today `Teacher`. |

## What a test-writer can do today

**The row ids in block C are final.** An id is never reused. C26 is retired, and the gaps at C26, C58, C59,
C63 to C69 hold no row.

Every row in block C has its expected value today, and no row is blocked. No row needs a stub, because each
one goes through `Engine::translate`, `Dictionary::lookup`, the generation test helper or a source scan. So a
test-writer can write all of them now, including every row that the "Added on 2026-11-05" data serves.

Those rows split by what they do before the implementer adds that data, read from the CLI on the tree as it
stands:

| Before the data lands | Rows | Note |
|---|---|---|
| Red | C55, C56, C70 to C84, C86, C87, C90, C92, C95 | C95 has no record yet. C55 and C56 print nothing at exit 0. |
| Green on arrival | C57, C85, C88, C89, C91, C93, C94 | Regression guards. Each must-not clause names a rule the store does not hold yet, so it holds trivially. `docs/standards/testing.md` asks for a proof that a test can fail: these seven need one, by hand, before they count. |

`review: pending` on a row does not hold back its test. A later tick by the owner can only change its expected
value through this file.

## Existing tests

| Test | Change |
|---|---|
| `engine_status_test.cpp`, `A09GenevaIsALiteralAndTheRowIsOk` (97-102) | Becomes C12. Rename it. |
| `engine_status_test.cpp`, `R04_a09_...` (354-368) | Second node UW `500004419`, `partial`. Replace `TraceStartsWith {"4"}` with a containment check on `11`. Rule 182 count 0. |
| `engine_status_test.cpp`, `N16_a09_...` (516-523) | Becomes C12's text. The "no `⟦`" assertion inverts. |
| `engine_status_test.cpp`, `P04_a09_...` (525-529) | Becomes C12's text and status. |
| `engine_status_test.cpp`, `K09_book_geneva_...` (733) | Becomes C45 and C51. Node 1 is `500004419`, and rule 182 count is 0. |
| `generation_test.cpp`, `N53_...` (451) | Becomes C49. |
| `rule_interpreter_test.cpp`, `D03RuleFour...` (506) | Input moves to `a book about Brisbane` (C44). C43 is new. |
| `rule_interpreter_test.cpp`, `RuleSetLoadsAllFiveGrammarKinds...` (88) and `N56_...` (892) | eng disambiguation count goes from 10 to 13. |
| `dictionary_lookup_test.cpp`, `RealFixedSetWordWith...` (135-140) | Becomes C53. The issue does not list this test. C52 is new. |
| `golden_loader_test.cpp`, `matching_row` (49-50) | The pair moves to C16, `a book about Brisbane`, `'n boek oor Brisbane`, `ok`. The comment naming A09 goes. The issue does not list this test. |
| `engine_status_test.cpp`, `A13NamesEnterTheGraph...` (90), `N12_...`, `R05_...`, golden row A13 | No change. They stay green under the owner's lower-case test. |

The probe ran `verstaan_tests` and `golden_tests` against the data above, the implementation in the tree
and the three engine notes dated 2026-11-05. The list above is every test that failed. The fixes for
verifier finding A broke no other test, and every golden row passed.

The other test-cases files named at the top of this file now carry the corrected rows.
