# 0030 — A capital with a record uses it, a sentence-initial capital tries the lower-case word first, and a capital with no record is a bare name

Date: 2026-11-05 · Status: Proposed. The owner accepts it at the hand-off.

## Context

`apply_name_literals` in `engine/src/engine.cpp` decides what a capitalised token is. Before this quest
no ADR owned that decision. Finding F10 of issue 188's verifier report names the gap in two parts. F10.1 asks
who is a name: the noun-only test, the hard-coded `"I"` and the ASCII capital test. F10.2 asks why every
name literal carries a bare `TEMP` tag, in the literal branch of `build_positions`.

The scene from finding F2: a user types an ordinary English sentence with a capital first letter.
`a book` gives `'n boek`. `A book` gives `boek van A`, "book of A", with exit 0. The store holds `A` as
a noun (`data/languages/eng/dictionary/a.yaml:2`), so the exact-case hit wins and the article never gets
its turn. No golden row sees this, because the fixed-set inputs start in lower case.

ADR 0025's amendment of 2026-11-04 left one more question to this ADR. A09 reads
`'n boek oor ⟦Geneva⟧`, partial, and A13 reads `John en Mary`, ok. The engine had to tell the two apart.

The owner ruled on the mechanism on 2026-11-04: **a place is a record.** A capitalised word with an
English record uses that record. When Afrikaans has no record for that UW, the word shows marked. A
capitalised word with no record is a name, and shows bare. The rule needs no person list. The owner also
ruled that the lower-case word wins on a sentence-initial capital, so `Car` gives `motor`.

Those two rulings met on `John`. `John` has no exact-case record, but `john` has one (`j.yaml:23034`, UW
`104446276`), and afr maps it to `kleinhuisie`. A user types `John and Mary`. With the lower-case word
always first, the screen shows `kleinhuisie en Mary`, "toilet and Mary", with exit 0. `john` and `car`
have the same shape: both are noun-only, and both have an afr partner. The field that separates them is
`priority`, 0 against 17. The owner ruled on this on 2026-11-05, and step 1 below carries the ruling.

## Decision

### F10.1: who is a name

Capitalised means the first character of the token is Unicode `Lu`. This is the test in SPEC §3.5. The
engine has no difference to name: §3.5 adds "no space" because a headword can hold a space, and a token
never does. So SPEC §3.5 does not change. `engine.cpp`'s ASCII test goes.

The engine takes each capitalised token through these steps.

| Position | Step | Result |
|---|---|---|
| Later in the sentence | Read the exact form. | A record: use it. No record: a name. |
| Sentence-initial | Read the lower-case form first. Then read the exact form. | See below. |

A sentence-initial token compares the two lookups.

1. A lower-case form that is noun-only with `priority` 0 on every entry counts as no word.
2. Neither form has a record: the token is a name.
3. Only one form has a record: the token uses that record.
4. Both forms have a record: the exact form wins only when its best `priority` is strictly higher.
   Otherwise the lower-case form wins, a tie included.

The tie is the rule-author's reading of the owner's "the lower-case word must win". The owner confirmed it
on 2026-11-05. A record leaves the tie when its `priority` rises, with no engine branch.

The lower-case form changes the first character only. A character that is `Lu` with no lower-case
mapping has no lower-case form, so only the exact form is read.

The decoder reads the first character as UTF-8. Malformed bytes are no capital: a cut sequence, an overlong
form, a surrogate and a value above U+10FFFF. `E0 81 81` is an overlong form of `A`, and it must not find
the article.

When the lower-case form wins, the candidate's surface is the lower-case form. A grammar rule that reads
`[all]` must see `all`. A mark still shows the word as the user typed it, as ADR 0025 says.

The noun-only test narrows. It kept `John` bare, and it also kept `Car` bare. Now it applies only to a
form with `priority` 0 on every entry, so `John` stays a name and `Car` finds `car`. The hard-coded `"I"`
goes. `i` is noun-only at 0, so step 1 removes it and the `I` records stand, which hold the pronoun. SPEC
§1 forbids a branch that names a language. `A` is 0 against `a` at 255, so the article wins.

### F10.2: the `TEMP` tag

`TEMP` stays on a name literal and goes nowhere else. The archive defines it:
`data/archive/wiki/English_grammar_Temporary_entries.wikitext` line 1 says a temporary entry is not
expected to be translated, and line 4 says the UNL shows it between quotes. `eng-ana-182` reads the tag
and gives the literal `LEX=N` and `POS=PPN`. A dictionary record never carries `TEMP`, so a record with a
capital takes none of those rules. `eng-ana-183` now reads `{TEMP|POS=PPN}`, so it reaches a literal and
the `Geneva` record alike.

### Each output

`docs/factory/issues/207-test-cases.md`, block C, holds the row for each one and wins over this table.

| Input | Output | Status | Why |
|---|---|---|---|
| `a book about Geneva` | `'n boek oor ⟦Geneva⟧` | partial | English record `500004419`, added here. Afrikaans has none. |
| `Paris` | `⟦Paris⟧` | partial | English record `112469372`. Afrikaans has none. |
| `a book about Paris` | `'n boek oor ⟦Paris⟧` | partial | A later capital consults the dictionary. |
| `a book about Brisbane` | `'n boek oor Brisbane` | ok | No record. A new-world place keeps its own, as the owner ruled on 2026-10-29. |
| `a book about Lyon` | `'n boek oor Lyon` | ok | No record. The owner accepted this cost; quest 217 adds the corpus's places. |
| `John and Mary` | `John en Mary` | ok | `john` counts as no word, and `John` has no record. |
| `a book about Einstein` | `'n boek oor ⟦Einstein⟧` | partial | English record `110126926`. Afrikaans has none. The owner accepted this on 2026-11-05. |
| `A book` | `'n boek` | ok | `a` beats `A` on priority. |
| `All the books` | `al die boeke` | ok | The surface is `all`, so `eng-dis-6` fires. |
| `Car` | `motor` | ok | The lower-case form is the only record, at `priority` 17. |
| `Cars` | `motors` | ok | The same. |
| `Children` | The output of `children` | ok | The same. Quest 209 owns that plural. |
| `The Book` | `die Book` | ok | `Book` has no record. See "A determiner stays on a name". |
| `the Car` | `die Car` | ok | `Car` has no record. A later capital takes no lower-case lookup. |
| `HELP` | `HELP` | ok | `hELP` has no record. The owner accepted this on 2026-11-05. |
| `Xyzzy` | `Xyzzy` | ok | No record. |
| `Émile` | `Émile` | ok | `É` is `Lu`. No record. The owner ruled a person's name stays bare. |

### Three months outrank the lower-case form

The owner ruled on 2026-11-05 that `March`, `May` and `August` read as the month at the start of a sentence.
Each English record gets a raised `priority`, so step 4 keeps the exact form. The engine gains no branch.

| Record | `priority` | Lower-case form | Output | Before this quest |
|---|---|---|---|---|
| `March` | 6 to 7 | `march` at 6 | `Maart` | `Maart` |
| `May` | 0 to 1 | `may` at 0 | `Mei` | `Mei` |
| `August` | 0 to 1 | `august` at 0 | `Aug` | `Aug` |

Each value is the smallest that wins, because `priority` has one other reader. ADR 0023's lexical choice
takes the highest-priority lemma entry for a UW in the target store. The shipped pair has `afr` as its
target, so these `eng` values change no output there. If English becomes a target, `March` still beats
`Mar`, `May` still comes before `may` in store order, and `August` now beats `Aug`. That last change is right.

`August` gives `Aug`, and that is a defect. Afrikaans holds `Aug`, `LST: ABB`, and `Augustus`, both at
`priority` 0, and ADR 0023's tie takes the first in store order. Correct Afrikaans is `Augustus`. This quest
does not fix it, and no row pins `Aug`.

A sentence that starts with the verb reads the month. `March on` gives `Maart aan`. The owner accepted this
cost.

**A re-import overwrites an edited `priority`.** `tools/importer/dictionary.py` writes each shard whole, from
the archive. A re-import restores the archive value and the archive `source`, and it drops records with no
archive line, such as `Geneva`. ADR 0020 already says a re-import must re-apply each `original` record. This
ADR extends that rule to these dictionary records. Each one sets `archive_path: original`, and its `line`
note says what changed: "priority 6 raised to 7", the ruling and the archive line it adapts. A search for
`archive_path: original` lists them.

ADR 0023 rejected raising `kar` and `doos`, because a dictionary record had no such marking. This ruling
marks three records and leaves that choice alone. `docs/standards/data.md` names grammar rules as the one
exception to its record rule, so it needs this second exception.

### `God` gets the first record with a quoted UW

The owner ruled on 2026-11-05 that `God` shows as `God`, by a raised `priority`. The store held no bare `God`
record to raise, so the owner chose a new one: UW `"God"`, with its quotes, `priority` 9. It is the first
record in the store with a quoted UW. The exact record is in `207-test-cases.md`.

Step 4 keeps the exact form, because 9 beats `god` at 8. The node is `"God"`, so generation treats it as a name
literal, and ADR 0025 shows it as itself. So `God` gives `God`, and `a book about God` gives `'n boek oor God`,
both `ok`. `Einstein` keeps a plain UW, so it stays marked. The record carries no `TEMP`, so `eng-ana-182` stays
silent. It carries `POS: PPN`, so `eng-ana-183` reads it.

Lower-case `god` still gives `beeld`. `god` has no capital, so it takes no capital path. A lookup is
case-sensitive, so it reads the six `god` entries and never this record.

The record has no archive line, so a re-import drops it, and ADR 0020's re-apply rule covers it. One record
makes no person list. Each later record of this shape needs its own ruling.

### A preposition does not vanish

`eng-ana-15` is the only rule that places a preposition. Its third slot reads `{XP|PUT|STAIL|CTAIL}`. A
preposition has no UW, so if that rule does not fire, the word has no graph node and leaves the text. A user
types `a book about cars.` and reads `'n boek motors`, with exit 0. `eng-dis-11` widened this fault: it strips
`about` to its preposition whenever the next word has a noun reading. The fault itself is older, because
`a book in a box.` lost its `in` before this quest.

The owner kept the full fix in this quest on 2026-11-05 and accepted its costs. It has four parts.

| Part | Change | Effect |
|---|---|---|
| The full stop | A punctuation token carries `PUT`. The archive expects it (`English_grammar_Temporary_entries.wikitext` line 19), and the engine gave a mark no feature. | `eng-ana-15` fires. `a book about cars.` gives `'n boek oor motors`, and `a book in a box.` gives `'n boek in 'n boks`. |
| No head | `afr-gen-237` and `afr-gen-238` write `oor` before a word that keeps `@about` with no relation. `afr-gen-4` drops `@about`, so a placed word takes one `oor`. | `about cars` gives `oor motors`, and `about old` gives `oor ou`. |
| No phrase can form | `eng-dis-12` strikes the preposition before a cardinal. `eng-dis-13` strikes it before a noun and `and`. | `about five books` and `a book about cars and books` keep every word, as before this quest. |
| Anything else | A token whose forest node stays live with `LEX=P` and no UW is marked. | `a book about few` gives `'n boek ⟦about⟧`, `partial`. No preposition leaves the text at exit 0 through this path. |

Two correct outputs sit outside this quest. `about five books` is `ongeveer vyf boeke`, and
`a book about five cars` is `'n boek oor vyf motors`. `five books` builds no phrase in any sentence today, so
a quest for cardinals owns both. `a book about cars and books` is `'n boek oor motors en boeke`, and quest 201
owns it, because a coordination under a preposition is the shape of A15's `and:01`. Their rows assert that
no word is lost and pin no wrong word as right.

A scratch probe ran the fix on the 1,500 most frequent words in six sentence shapes, 9,000 inputs. No input
lost a word for `about` at exit 0, and none wrote `oor` twice. An input can still lose `about` at exit 2:
`a book about old` gives `'n boek ⟦old⟧`, because the pass cannot place the word.

### A15's name node

A15's name node is UW `112469372`, the eng store's `Paris` record. It is not the corpus's `500003943`,
which no dictionary holds. Afrikaans has no record for `112469372`, so the node shows `⟦Paris⟧`. Quest
201 builds the graph around this node, and quest 215 writes the rest of the text. Quest 217 says which
UW the Afrikaans record carries.

`SEM: PLA` on this record means "plant" in `tagset.yaml`, and `PLC` means "place". The UW is the herb
genus `Paris`, as `dictionary_lookup_test.cpp:126` already notes. The ruling stands on the record it
names, and quest 217 meets this fact when it chooses the shared UW.

### A determiner stays on a name

`the Car` keeps its article and gives `die Car`. Today it gives `Car`, so the text loses a source word
with status `ok`, the loss ADR 0025 rejects. `afr-gen-35` and `afr-gen-36` widen to `{N|^LEX}`, the shape
issue 182 gave `afr-gen-4`. The widening reaches a node with no target entry too, so row N53 reads
`'n ⟦box⟧`.

### Only the first character folds

The owner accepted this on 2026-11-05. `HELP` shows `HELP`. A full fold would read `US` as `us` and `WHO` as `who`, and neither is rare. An
all-capital word and an abbreviation have the same shape, and the store cannot tell them apart. So the
engine leaves them alone.

### Unicode without a port dependency

`docs/standards/cpp.md` allows the engine no port dependency, so ICU is out. The engine holds one sorted
table of the `Lu` code points and their simple lower-case mappings. The table is fixed at Unicode 16.0, with
1,858 `Lu` code points. A pytest checks the table against whichever Unicode version the running Python
carries. CI's Python 3.13 has Unicode 15.1, with 1,831 `Lu` code points. Quest 29's capital pin reads the
Python that runs the compiler, so a newer or older Python can differ from the table on a code point that
Unicode added between the two versions.

### SPEC

The mechanism adds no store file, so SPEC §3.3 does not change. `Geneva` is one more record in
`dictionary/g.yaml`. SPEC §3.5 does not change, as F10.1 above states.

## The accepted cost of the lower-case test

The owner accepted this cost on 2026-11-05, on the figure 65,129. So `Dad`, `Auto` and `Anatomy` show bare with
exit 0, as they do today. `Peter`, `Henry`, `Victor` and `Mike` show bare too, and that is the purpose of the
test.

Each figure below counts headwords in the eng store whose first character is `Ll` and that hold no space.

| Figure | That set, as the owner saw it | Without the six below |
|---|---|---|
| Noun-only | 68,782 | 68,776 |
| Noun-only at `priority` 0, so no word | 65,129 | 65,123 |
| Of those, also with an exact-case record, which stands as it does today (`Comrade` shows `⟦Comrade⟧`) | 475 | 475 |
| Of those, with no exact-case record, so bare | 64,654 | 64,648 |

Six headwords end in a full stop: `lbf.`, `no.`, `oz.`, `s.t.p.`, `ux.` and `var.`. The tokeniser splits each
one, so no token can equal it. The right column is the set a token can reach, and it is the verifier's count.
The owner's 65,129 includes the six, and no output differs.

## `New York`: quest 217 owns it

The owner ruled on 2026-11-05 that quest 217 owns `New York`. This ADR pins no output for it, and quest 207
has no test on it. `New` has an English record (`n.yaml:3914`), so the rules above read it as a word.

Until quest 217 lands, `a book about New York` prints `'n boek nuut ⟦about⟧ ⟦York⟧`, `partial`. This is a
known result and not a ruling. No test holds it.

## Rejected

| Option | Why not |
|---|---|
| The exact form first (today's order) | `A book` stays `boek van A`. The store holds `A` as a noun. |
| A list of people, or a new store file of names | The owner ruled the rule needs no person list. The list also grows without an end. |
| The corpus's shape decides | The corpus gives `Shakespeare` a UW and most people quoted literals. The owner ruled the store decides. |
| Keep the noun-only test as it is | `Car` stays bare against the owner's ruling. |
| Narrow `eng-dis-11` to names | `a book about cars` keeps `om`, the wrong word. The full-stop fault stays for every preposition. |
| Narrow `eng-dis-11` and add no mark | A word with a noun reading that is not a noun, such as `few`, still strips `about`, and the word vanishes at exit 0. A D-rule can test one reading and cannot test "every reading". |
| An engine branch for the months | The owner ruled the record decides. |
| `God`: no record, and `god`'s six entries lowered from 8 to 0 | It gives the same outputs, but it lowers six archive records where the ruling raises one word, and `God` would hold no record. |
| `God`: a new record with `god`'s UW `109505418` | It gives `⟦God⟧`, `partial`, not the output the owner names. Afr has no record for that UW. |
| The lower-case test, and also `frequency` under 10 | It keeps 62,840 headwords bare, not 65,129, and `Dad` finds its word. But the threshold has no source and fits `john` at 9. A name at 10 or more reads as a word. |
| The lower-case word always wins, and the store loses `john` | A13 passes, but `Peter` reads as `peter`. Each later name needs its own deletion, which is a person list by subtraction. |
| Keep `"I"` in a branch | SPEC §1 forbids a language in a branch, and the lower-case test already gives the right answer. |
| Fold the whole token | `US` reads as `us`. See "Only the first character folds". |

## Consequences

- A person with a record shows marked. `Einstein` has one, so `a book about Einstein` gives
  `'n boek oor ⟦Einstein⟧`. 2,565 capitalised headwords hold `SEM: HUM`. The owner accepted this on
  2026-11-05.
- A person's name with a lower-case word that counts as a word does not show bare at the start of a
  sentence. `Penny` gives `⟦Penny⟧` and `Holly` gives `hulsboom`; today both are bare. 3,653 noun-only
  forms have a `priority` above 0 and now find their word, as `Car` does. `Bob`, `Jack` and `Tom` have a
  reading that is not a noun, so they show `⟦Bob⟧`, `⟦Jack⟧` and `⟦Tom⟧`, as they do today. Later in a
  sentence `Bob`, `Penny` and `Holly` are bare names. `Jack` and `Tom` have exact-case records, so they
  show marked there too.
- A sentence-initial place with a lower-case homograph reads as the word. `Turkey` gives `kalkoen`,
  while `a book about Turkey` shows `Turkey`. A later `Turkey` record at `priority` 0 does not change
  the first output, because the lower-case form holds a higher priority. `China` shows bare, because
  `china` counts as no word.
- A name the pass cannot place still shows marked, as ADR 0025 says. `book Brisbane` gives
  `boek ⟦Brisbane⟧`, as today.
- `book Paris` takes `eng-ana-10`, because the `Paris` record is `POS: NOU`, and the output marks both
  words. No row pins it. `Geneva` is `POS: PPN`, so `book Geneva` keeps ADR 0025's output.
- `eng-dis-11` also mends a plain sentence: `a book about cars` gives `oor`, not `om`.
- An exact-case record loses to its lower-case form at the start of a sentence, on a tie or on priority. So
  `Earth` gives `grond`, where `a book about Earth` reads the exact record. 33 capitalised headwords with an
  Afrikaans partner lose this way, counting a headword whose first entry's UW has an afr record. Any entry's
  UW gives 45. 21 of the 33 lose on a tie: `Angle`, `Angles`, `August`, `Cretaceous`, `D`, `Earth`, `Earths`,
  `Mar`, `March`, `Marches`, `Mass`, `Masses`, `May`, `Midweek`, `Modern`, `Moon`, `Moons`, `New`, `Podcast`,
  `Wed` and `Whites`. 12 lose on priority: `A`, `As`, `Ask`, `Bake`, `Be`, `Green`, `He`, `Miss`, `Misses`,
  `Obey`, `Sat` and `White`. The owner's ruling removes `March`, `May` and `August`, which leaves 30.
  `Mar` and `Marches` stay on the list.
- A capital after a comma or a colon is a later capital, so it takes the exact form. `Well, A book` gives
  `maklik boek van A`, exit 0, and `Note: A book` gives `⟦Note⟧ boek van A`. `A` the noun stands there.
- Any full stop counts as a sentence end. So `Mr. Holly` gives `Meneer hulsboom` and `Mr. Penny` gives
  `Meneer ⟦Penny⟧`. The owner accepted this as a known cost in this quest, and a new side quest addresses it.
  No row pins these outputs, and they are not correct.
- Marking a live preposition changes some exit codes. `a book about given books` gave `'n boek om boeke`, exit 0,
  and now gives `'n boek boeke ⟦about⟧`, exit 2. The mark shows a gap that the old word hid.
- `Engine::generated` meets the same rule. ADR 0028's row T105 stands: `Slumbrous` on `basic` has no
  record, so it is a name. T106 stands: on `phone` the lower-case record marks it as `⟦Slumbrous⟧`.
- Tests at `tests/unit/engine_status_test.cpp:97-102`, `:354-368` and `:516-529` change, and the
  test-cases file lists the others the issue does not name.
