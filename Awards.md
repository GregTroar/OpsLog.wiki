# Awards

> 🇫🇷 Cette page en français : **[Diplômes](Awards-fr)**

OpsLog has a flexible awards engine. Award **definitions** and reference lists are
shared **globally** across profiles.

## Built-in awards

DXCC, WAS / WAZ / WAC, WPX, IOTA / POTA / SOTA / WWFF, **DDFM** (French
departments), **DLD** (DARC DOK), **H26** (Helvetia 26 cantons), the US
counties (USA-CA), **EADX100** and **TPEA** (URE, Spain) with their 5-band, SAT
and VHF-UHF versions (built by EA1CJ, thank you), and more — tracked **worked / confirmed / validated** by
band and mode.

The awards panel has a **mode filter** (All / CW / Phone / Digital) that
applies to the whole award — bands, counts, confirmations and the contacts
behind a cell — and stacks with the worked/confirmed filter, so "worked on CW
but not confirmed on CW" is one click. Reference lists sort by reference or by
description.

## The US state matrix

WAS is worked state by state **and band by band**, and a total does not help in
the seconds you have to decide whether to call. Type a US callsign and a sixth
tab appears beside *Stats / Info / Awards*, **labelled with the state itself**
(NJ, KS…). It shows the same band × mode matrix the entity one does — for that
station's state.

The colours mean the state: worked, confirmed. The dot still means the
callsign, so you can see at once whether the slot fills a WAS hole and whether
this very station would be a dupe on it.

It covers Alaska and Hawaii too: they are separate DXCC entities and both count
for WAS.

The tab is offered only when the station has a state, and it sits **last** so
that its appearing never moves the five tabs your eye and your F-keys already
know. **F6** reaches it while it is there.

*Settings → General → Open the US States tab on a US callsign* selects it by
itself. It is **off** by default, and it follows the STATE rather
than the keystrokes: a lookup refreshing the same state will not yank the tab
back while you are reading something else.

## Variants — DXCC, 5BDXCC, DXCC CW…

DXCC is not one award. The ARRL issues DXCC Mixed, DXCC CW, DXCC Phone, DXCC
Digital, 5-Band DXCC and a DXCC for each band, and a card credited to one of
them counts for that one alone.

So the awards panel keeps **one DXCC** with a **variant** list beside it. Pick
*CW* and the whole page — bands, counts, matrix, the contacts behind a cell —
is recomputed over CW contacts only. Pick **5-Band DXCC** and only 80, 40, 20,
15 and 10 m are shown, the five bands the award is made of.

The mode buttons disappear while a variant is selected: the variant already
says which modes count, and *DXCC CW* filtered on Phone means nothing.

A variant is part of the award's JSON, so an award of your own can have them
too — a list of `variants`, each naming the bands, modes or emission it keeps.

### Variants in the JSON

Each entry of `variants` is one view. Every key is optional except `code`.

| Key | What it does |
|---|---|
| `code` | The view's identifier, shown in the selector (`CW`, `20M`, `5BEADX100`…). Matched case-insensitively. |
| `name` | The label shown instead of the code. |
| `bands` | Only these bands count (`["40m","20m"]`). |
| `emission` | Only these mode classes count: `CW`, `PHONE`, `DIGITAL`. |
| `modes` | Only these ADIF modes count (`["FT8","RTTY"]`). |
| `prop_mode` | Only these ADIF propagation modes count (`SAT`, `EME`, `MS`…), compared case-insensitively with the QSO's PROP_MODE. A QSO with no PROP_MODE but a satellite name counts as `SAT`. |
| `confirm` | Replaces the award's confirmation sources for this view: `lotw`, `qsl`, `eqsl`, `qrzcom`, `hamlog`, `custom`. |
| `count_band_slots` | Counts reference × band instead of references: the same reference on 20 and 40 m is two. |
| `count_mode_slots` | The same over the three mode classes (CW, Phone, Digital). |
| `threshold` | Only used with a slot count: the number of references wanted on EACH band (or mode class). |
| `threshold_bands` | The bands that `threshold` applies to. Empty means the view's own bands. |
| `grant_code` | The ADIF credit code(s) that mark a QSO as submitted (S) or granted (G) for this view, comma-separated (`DXCC_BAND,DXCC_20M`). |
| `count_by` | The counting unit: `["band"]`, `["mode"]` or both. Absent, the view inherits the award's. Replaces the two `count_*_slots` keys, which are still read. |
| `where` | Conditions ADDED to the award's (see below). |
| `scope_rules` | Date exceptions ADDED after the award's. |
| `goal` | Replaces the award's goal for this view. |
| `station` | Replaces the award's station rule for this view. |
| `valid_from` / `valid_to` | Narrow the award's window: the later start and the earlier end win. |

A variant can only **narrow** the award: `bands`, `emission`, `modes` and
`prop_mode` are intersected with the award's own lists, never added to them.

**`threshold`** sets the bar of a slot-counted view — 5BDXCC is
`count_band_slots: true`, `threshold: 100`, `threshold_bands` the five bands:
a hundred on EACH band, not five hundred in all. Levels such as "35 of 52" are
written in a `goal` (below).

**Dates.** `valid_from` / `valid_to` exist on the award (QSOs outside the window
do not count), on each reference (the reference did not exist before or after
that date — a deleted DXCC entity is its `valid_to`), on a variant (narrowing
the award's) and in `scope_rules` (a window for some contacts or references
only). Always written `YYYY-MM-DD`.

### The rules in the JSON

Everything the Rules, Goal and Views tabs write is plain JSON on the award, so
an award file can carry it. An export is written as `"version": 2`.

```json
"where": [
  { "field": "prop_mode", "op": "ne", "value": "RPT" },
  { "any_of": [
      { "field": "my_state", "op": "eq", "value": "NY" },
      { "field": "my_state", "op": "eq", "value": "NJ" } ] }
],
"scope_rules": [
  { "when": [{ "field": "band", "op": "eq", "value": "6m" }], "valid_from": "1992-07-10" },
  { "when": [{ "field": "band", "op": "eq", "value": "6m" }], "refs": ["AV","SO"], "valid_from": "2007-11-24" }
],
"station": { "same": "my_dxcc" },
"count_by": ["band"],
"goal": {
  "basis": "confirmed",
  "levels": [ { "name": "Medalla", "threshold": 35 }, { "name": "Placa", "threshold": 0 } ],
  "steps":  [ { "from": 100, "every": 25, "to": 300 } ],
  "require": [
    { "label": "EA, EA6, EA8, EA9", "refs": ["EA","EA6","EA8","EA9"] },
    { "min": 100, "each_band": ["80m","40m","20m","15m","10m"] }
  ]
}
```

| Key | Values |
|---|---|
| `op` | `eq`, `ne`, `in`, `not_in`, `empty`, `not_empty`, `matches`, `not_matches`. `value` is a string or a list. `any_of` holds conditions of which one must hold. |
| `station.same` | `my_dxcc`, `my_state`, `my_cnty`, `station_callsign`. `station.radius_mi` is the distance rule. |
| `goal.basis` | What counts towards the goal: `worked`, `confirmed` (default), `validated`, `granted`. Not in the editor: JSON only. |
| `require[]` | `refs`, `min`, `group`, `min_modes`, `min_bands`, `each_band`, `each_mode`, `each_group`, `label` — see *Tab 5 — Goal*. |
| `goal.min_bands` | A reference counts towards the header, the badge and the levels only once held on this many bands. 5BEADX100: `"min_bands": 5` with levels at 100, 125… Reference-counted awards only. |

On a **reference**, three keys go with the code and the name: `matchers` (a
list of `{ "field", "match_by": "pattern" | "callparts" | "list", "pattern",
"list" }`), `replaces` (a list of codes) and `required` (`true`).

### Every key, in one table

An export file is `{ "version": 2, "awards": [ { "def": {…}, "references": [ … ] } ] }`.

**`def` — the award**

| Key | Type | Meaning |
|---|---|---|
| `code`, `name`, `description`, `url`, `ref_url` | text | Identity. `code` is unique. |
| `valid` | bool | The award is in use. |
| `valid_from`, `valid_to` | `YYYY-MM-DD` | Contacts outside the window do not count. |
| `annual_reset` | bool | The award restarts every year (period picker). |
| `type` | `QSOFIELDS` (default), `DXCC`, `REFERENCE`, `GRID` | Where the reference comes from. |
| `field` | QSO field | The field read: `dxcc`, `state`, `cnty`, `region`, `iota`, `pota_ref`, `sig_info`, `qth`, `note`, `callsign`, `grid`, `cqz`, `ituz`, `cont`, `prefix`… any ADIF field, promoted or not. |
| `match_by` | `code` (default), `description`, `pattern`, `refpattern`, `callparts` | How the field is compared with the list: the code, the reference's name, the award `pattern`, each reference's own `pattern` only, or a piece of the callsign. |
| `exact_match` | bool | The whole field must equal the code; otherwise the code may be found inside it. |
| `pattern` | regex | Award-level regular expression; group 1 is the reference. |
| `leading_str`, `trailing_str`, `prefix` | text | Stripped before matching / added in front of what was found. |
| `or_rules` | list | Fallback rules tried in order when the main one finds nothing: `{ field, match_by, pattern, exact_match, prefix }`. |
| `dynamic` | bool | No fixed list: any value found counts (POTA, SOTA…). |
| `dxcc_filter` | list of numbers | Only contacts with these entities. |
| `valid_bands` | list | Only these bands: `"160m"`, `"20m"`, `"2m"`, `"70cm"`… |
| `emission` | list | `CW`, `PHONE`, `DIGITAL`. |
| `prop_mode` | list | ADIF propagation modes (`SAT`, `EME`…). |
| `confirm` | list | What makes a contact Confirmed: `lotw`, `qsl`, `eqsl`, `qrzcom`, `hamlog`, `custom`. |
| `validate` | list | What makes it Validated: the same sources plus `credit` (CREDIT_GRANTED carries one of `grant_codes`). Any one is enough: `["credit","lotw"]` is either. |
| `grant_codes` | text | ADIF credit codes, comma-separated, read for Submitted and Granted. |
| `include_deleted` | bool | Entity awards: count the deleted entities. |
| `count_by` | `["band"]`, `["mode"]`, both | Counting unit; absent = one per reference. |
| `where` | conditions | Every one must hold (see `op` above). |
| `scope_rules` | list | Date exceptions, see below. |
| `station` | `{ same, radius_mi }` | Where the contacts were made from, see below. |
| `goal` | object | What earns the award, see above. |
| `variants` | list | Views, see *Variants in the JSON*. |
| `ref_display` | `ref`, `name`, `both` | What the QSO grid's award column shows. |

**`references[]` — the list**

| Key | Type | Meaning |
|---|---|---|
| `code`, `name` | text | The reference and its description. |
| `dxcc` / `dxcc_list` | number / list | The entity (or entities) the reference belongs to; a contact from another entity does not match it. Also gives the Prefix column. |
| `group`, `subgrp` | text | Free grouping, used by `require.group` and `each_group`. |
| `pattern` | regex | The reference's own regular expression. `^(OU\|OR)$` accepts two spellings of one province. |
| `valid` | bool | `false` hides the reference from the list. |
| `valid_from`, `valid_to` | `YYYY-MM-DD` | The reference existed only then (a deleted entity's `valid_to`). |
| `matchers`, `replaces`, `required` | | See above. |

**Fine points**

- `matches` / `not_matches` take a **regular expression**, not a substring. It is case-insensitive and not anchored: `"/MM"` matches anywhere in the call; write `"/MM$"` for the end only.
- `scope_rules`: for each contact, the **most specific** rule that applies **replaces** the award's dates, in both directions. It is not an extra restriction. A rule naming `refs` beats one that does not; then the one with more conditions; then the later one. `"exclude": true` makes the contacts it names never count. The reference's own window still applies on top.
- `station.same` splits the log by that field (`my_dxcc`, `my_state`, `my_cnty`, `station_callsign`) and computes the award for **one** value. By default that is the value most contacts carry, and you can change it above the table. Contacts with the field **empty** are attached to the value in force, and the panel says how many. Contacts with **another** value are left out, and counted as well.
- `station.radius_mi` is a distance from your locator, applied on top of `same`: both must hold.

**The mode buttons** (All / CW / Phone / Digital) are hidden while a variant is
selected, on purpose: the variant already says which modes count.

Instead of writing the usual views by hand, an award can declare them in one
`endorsements` block, and OpsLog builds them:

```json
"endorsements": {
  "prefix": "DXCC",
  "modes": true,
  "bands": ["160m","80m","40m","30m","20m","17m","15m","12m","10m","6m"],
  "band_slot_codes": true,
  "five_band": { "bands": ["80m","40m","20m","15m","10m"], "threshold": 100 },
  "satellite": true
}
```

`prefix` gives the credit codes (`DXCC_MODE`, `DXCC_BAND`…), `modes` the CW,
Phone and Digital views, `bands` one view per band, `five_band` the 5-band view,
`triple_play` the three modes counted in slots, `satellite` the SAT view.

## W, C, V — and S, G

Each cell of the matrix carries a letter:

| | |
|---|---|
| **W** | worked |
| **C** | confirmed (a QSL, eQSL, a card) |
| **V** | validated — LoTW, or whatever the award calls proof |
| **S** | submitted for credit |
| **G** | credit granted |

**S** and **G** come from the ADIF `CREDIT_SUBMITTED` and `CREDIT_GRANTED`
fields of the QSO, matched against the award codes the variant declares
(`DXCC_BAND`, `DXCC_MODE`…). Reading accepts every spelling in use — an issuer
writes `DXCC_CW` where the standard says `DXCC_MODE` — but what OpsLog WRITES
is the code the ADIF Credit enumeration defines, because that field is read by
the award programmes themselves. They are the end of the road and outrank the
rest: a slot sent to the ARRL is further along than a LoTW match, which is the
question this matrix is really asked — *what is still in flight*.

**Update credits** in the QSL Manager (with LoTW selected) asks LoTW which
confirmations it has applied to an award and copies them onto your contacts.
You can also set the fields by hand, on one QSO or on a selection, from the
Recent QSOs grid.

The two are **merged, never replaced**: a credit you typed in for a paper card
you posted to the ARRL survives every download, and LoTW's own credits are
added beside it.

A cell reads **G** on the strength of ONE of the contacts behind it. Click it
and the **Credit** column names which: **G** credited, **S** submitted, **M**
matched by the issuer but not yet claimed.

### Declaring an application

An application is made of contacts, so it starts where the contacts are:
select them in the log, right-click, **Declare n submitted for an award**, pick
the award. The slots turn **S**; when the credit is granted, the next download
turns the same contacts **G** without being told anything.

**Every view the contact feeds is submitted with it.** A 20 m CW contact
declared for DXCC earns the mixed credit, the CW one and the 20 m one — the
issuer credits it to each category it qualifies for, and an operator who picked
"DXCC" has not decided to leave his band and mode credits behind. The answer is
worked out per contact, because the same application holds a 20 m CW card and a
40 m SSB one.

**The list is built from your selection**, not from the catalogue: an award
appears only if it would actually count one of these contacts, and says how
many. Awards granting no ADIF credit never appear — POTA, SOTA and most
national awards issue none — and when you follow a set of awards, the list
holds those.

### The Rules panel

Every award page carries a folded **Rules** line. It says what THIS view read:
what counts as C and as V, the field a custom confirmation reads, the credit
codes, the bands, the modes, and the one-station rule where there is one —
*50 miles around JN36 — 0 contact left out*, the zero included.

It is the answer to "why that number": the rule is stated whether or not it
changed anything, because a rule only mentioned when it bites is one an
operator meets for the first time on the day a count drops.

### Import credits — an award that answers somewhere else

LoTW answers for the ARRL awards and for nothing else. IOTA's answer is on the
RSGB's site, under *My IOTA*, and it comes back as a CSV: one line per island,
naming the contact that earned it.

**Import credits**, on the award's own page, reads that file. Each line is
matched to its contact by callsign, time, band and mode, and the contact is
marked with what the issuer said about it:

| The file says | OpsLog writes | The matrix shows |
|---|---|---|
| Accepted / Credited | `CREDIT_GRANTED` | **G** |
| Active / Pending | `APP_OPSLOG_IOTA_MATCHED` | **C** — the issuer has matched it, you have not claimed it |

The reference itself is filled in when the contact has none — the file states
it — and never overwritten when it has one.

**A line whose contact is not in your log is listed, never created.** That list
is worth reading: it is where your log and the issuer disagree about a
callsign, a time or a band.

The headers are read loosely (*Ref. No.*, *Reference*, *IOTA*; *Callsign*,
*Call*; *UTC*, *Date*), so another programme's export works the same way.

### The map

An award whose references are a country's subdivisions can be read as a map:
the fifty US states (WAS), the ninety-six French departments (DDFM). It answers
the question the table does not — WHERE the holes are. Three missing in New
England and three missing across the Mountain West are the same number on a
table and two completely different evenings on the air.

It is offered from the references, not from the award's name: your own award
over the same set gets the map too. The band or mode selector on it is the one
from the grid, so the two can never be counting different things, and clicking a
shape opens the contacts behind it.

French geometry: IGN ADMIN EXPRESS via france-geojson, Licence Ouverte (Etalab).

## A period: this year, last year, or two dates

Beside the mode filter there is a **period**: **All**, **This year**, **Last
year**, or **Period** with two dates of your own. It answers the question a
lifetime total cannot — *how many entities did I work, and confirm, in that
window* — for any award, not only the yearly ones.

It is not a filter on the rows. The award is **recomputed over that period**,
so the counts, the band matrix, the reference list, the per-band pills and the
contacts behind each cell all describe the same set of contacts. A count for
2026 above a matrix covering twenty years would be worse than no filter at all.

The dates are **inclusive at both ends** and in **UTC** — the same day the QSO
is stamped with. A contact at 23:30 local on 31 December may well be a
1 January contact, and it is counted as one.

Either box of a custom period can be left empty: a *from* with no *to* is
"everything since the club started". Typed backwards, they are swapped rather
than handing you an empty award.

## The CQ DX Marathon

The [CQ DX Marathon](https://dxmarathon.com/) runs from **00:00 UTC on
1 January to 23:59 UTC on 31 December** and starts again every year. One point
per **DXCC entity** worked plus one point per **CQ zone**, each counting once
whatever the band and whatever the mode, and **no QSL is required**.

**It is not a separate award here, it is a period.** Read DXCC over *This year*
and that is your entity score; read WAZ over *This year* and that is your zone
score; the total is the two added together. The award carries a **DX MARATHON**
badge while the period is on the current year, so you can see which question
is being answered.

OpsLog did ship two awards for it, DXMAR and DXMARZ. They were DXCC and WAZ
with a flag on, and nothing more; they are gone, and so are their rows in your
list.

### The switch

**Settings → Awards → DX Marathon.** With it on, the **whole application**
judges "new" on the current year:

- the entity badge and the band/mode matrix in the entry strip — an entity in
  the log since 2019 and not worked since reads as a **new one**;
- the cluster colours, by the same rule;
- a **MARATHON** badge says why the verdict changed.

Off by default, because for everybody else DXCC is a lifetime count and always
was. The per-callsign figures are never windowed: *I have worked this station
before* is true whatever you are chasing.

> The four Marathon classes — Unlimited, Limited, Formula 100W, Formula
> Unlimited — differ by power and antenna, not by what counts. OpsLog counts;
> which class you enter is your own declaration.

### An award of your own that restarts every year

Any award you write can carry **Restarts every 1 January**, in the award editor
beside *Valid from* / *Valid to*. A club challenge scored over the year is the
usual case: the awards panel then opens it on the current year instead of on a
lifetime total that means nothing for it.

It is **not** a third date. *Valid from* and *Valid to* bound the award itself
and the engine enforces them everywhere; this flag says the award has no end,
only a year — so it sets the period the panel opens on and leaves the picker
free to go back, which is the only way "what did I score last year" can be
answered at all.

## Making an award — the window, screen by screen

### Where it is

**Award menu → Award management**, or the pencil at the top of the Awards
panel. Same window.

On the left, your awards, sorted by code, with a green dot when the award is
valid. A **local** badge marks an award that is yours and that OpsLog does not
ship. At the foot of the list, **New award**, and beside it **From…**, which
starts the new award from a template instead of a blank page:

| Template | Starts you with |
|---|---|
| **List award** | A reference list read from a QSO field by code — the shape of most regional awards. |
| **Field award** | No list: any value found in the field counts (dynamic references). |
| **Per band** | A list award counted once per band (reference × band). |
| **One country** | A list award counted for one origin: contacts made from one DXCC entity, the others set aside. |

On the right, eight tabs. Each answers a different question and they are in the
order you need them. A line under the tab bar says at all times what the current
tab decides.

| Tab | The question it answers |
|---|---|
| 1 Award info | What the award is, and which contacts are even looked at |
| 2 Award type | Where the reference comes from in a contact |
| 3 Confirmation | What counts as proof |
| 4 Rules | Which contacts count, with which dates, from which station |
| 5 Goal | What earns the award: unit, levels, stickers, requirements |
| 6 Views | The views offered in the panel: per band, per mode, satellite |
| 7 References | The list to collect |
| 8 Test | Why a contact counts or not — one callsign, or the whole log |

Tabs 1 to 3 and 7 are enough for most awards. Tabs 4 to 6 are for the awards
whose rules say more than "work every reference on the list".

---

### Tab 1 — Award info: what the award IS

Nothing here decides what a contact matches. Everything here decides **which
contacts are even looked at**.

| Field | What it does |
|---|---|
| **Code** | The short name, uppercase. Everything else refers to it: the grid column, the filter, the ADIF credits. |
| **Award name** | The full name, the one an operator reads. |
| **Valid** | Unticked, the award stays but is no longer computed or shown. |
| **Description** | One free line. |
| **Award URL** / **Reference URL** | The organiser's page, and the page of their official list. Two links from the panel. |
| **The column shows** | What the QSO grid's column displays: the reference (`D74`), its description (`Haute-Savoie`), or both. |
| **Valid from / to** | The award's own window. A contact before it does not count — DXCC starts on 15 November 1945. |
| **Restarts every 1 January** | Counted over a calendar year, like the CQ DX Marathon. The panel then opens on the current year. |
| **Count deleted entities** | For awards whose references ARE the DXCC entities: the 340 that exist, or the 401 of all time. |
| **DXCC filter** | The entities this award applies in. A contact made elsewhere never reaches the matcher — which is what makes half of many regexes pointless. |
| **Valid bands** / **Valid modes** / **Emission** | Empty = all. |
| **Count each band separately** | Unticked: one contact on any of those bands is enough. Ticked: the reference counts **once per band** — that is exactly what the DXCC Challenge is, and the total becomes references × bands. |

---

### Tab 2 — Award type: where the reference comes from

This is the tab that does the work.

**Award type** — `QSOFIELDS` reads a QSO field, `CALLSIGN` works on the
callsign itself (that is WPX).

**Dynamic references** — ticked, any value found counts, with no list to
declare. That is POTA: nobody holds the complete list of parks, and an unknown
park is a valid reference. Unticked, only the references in the References tab
count.

**Search in field** — any ADIF field. The promoted ones (`dxcc`, `state`,
`county`, `iota`, `darc_dok`, `region`…) and all the others, which live in the
extras. One special choice: **no field at all**, for an award whose references
you assign by hand.

**Match by** — five ways to recognise the reference:

| Mode | What it does |
|---|---|
| **code** | The field holds the reference as it stands (`D74`, `EU-001`). |
| **description** | The reference's **name** is somewhere in a free-text field — the prefecture in the QTH, the department in the address. See below: a name has to be a whole word. |
| **pattern** | A regex belonging to the award; group 1 is the reference. That is how a postcode becomes a department. |
| **ref regex** | The award searches nothing; **each reference** carries its own regex. |
| **call parts** | The same, in a language you can read: `suffix1=D,E`. See its own chapter. |

In those last two modes the award's **Pattern (regex)** field is greyed out: it
is not read at all.

**Exact match** — the field *is* the reference, rather than containing it.

**One reference per QSO** — when several match, keep none and list the contact
under **missing refs**. It is a deliberate refusal: better that you decide than
that a credit is drawn by lot.

**Leading / trailing string** — stripped from the field before searching.
**Prefix** — put in front of every reference found: an operator writes `74` in
STATE while the codes are `D74`.

**Fallback searches (OR)** — tried in order, **only if nothing has matched
yet**, and the first hit wins. Each has its own field, mode and regex: that is
how an award reads the address, and failing that the QTH.

---

### Tab 3 — Confirmation: what you accept as proof

Two separate answers, deliberately:

- **Confirmation** (worked → confirmed): paper card, LoTW, eQSL, Club Log,
  QRZ.com, HAMLOG — tick what counts as proof for **this** award.
- **Validation** (confirmed → validated): usually stricter. It is the panel's V
  column.

**Custom source** — an ADIF field you name, for an award that answers somewhere
else. An empty value means any non-empty content confirms.

---

### Tab 4 — Rules: which contacts, which dates, which station

Award info gives the award ONE window and one set of bands and modes. Real
rules are often finer than that, and this tab says them.

**Conditions** — tests on the contact, all of which must hold. Each row is a
field, an operator and one or more values:

| Operator | The contact counts when the field… |
|---|---|
| `=` eq / `∈` in | is one of the values |
| `≠` ne / `∉` not_in | is none of the values |
| `∅` empty | is empty |
| `≠ ∅` not_empty | holds anything |
| `~` matches / `!~` not_matches | matches (or does not match) one of the regexes |

The field can be any ADIF field, including the ones OpsLog keeps in the extras,
and your own station's fields: `my_dxcc`, `my_state`, `my_cnty`, `my_grid`,
`station_callsign`. Values are compared without regard to case. Examples: no
repeater contacts (`prop_mode` ≠ `RPT`), only contacts that carry both
locators (`gridsquare` not empty), only contacts made from one state (`my_state`
= `NY`). A contact refused by a condition is out of scope, and the QSO editor
says which condition refused it.

**Date exceptions** — when the award's dates are not the same for everything.
The TPEA counts from 1 March 1979, but on 6 m only from 10 July 1992, and for
seven provinces on 6 m only from 24 November 2007. Each row names:

- the **references** it is about (empty = all of them),
- the **conditions** of the contacts it is about (`band` = `6m`),
- its own **from** / **until** dates — or **excluded**: those contacts never
  count for those references.

When several rows apply, the **most specific** wins: a row naming references
beats one that does not, then the one with more conditions. Two rows naming the
same contacts and the same references with different dates are refused on save
— one of them is a mistake. A reference's own dates still apply on top.

**Station** — where the contacts were made from.

- **Radius (mi)** — every contact must be made within this distance of one
  location: the 50-mile rule of WAS and WAZ, 200 km for VUCC. The location is the locator
  most of your contacts were made from (MY_GRIDSQUARE); a contact made further
  away is set aside. A log that never records MY_GRIDSQUARE has no rule applied.
- **Same** — the award counts for ONE origin: one DXCC entity (`my_dxcc`), one
  state, one county or one station callsign. DXCC and the EADX100 want contacts made
  from one entity (Spain for the EADX100); a log holding years in two countries is two applications. The
  Awards panel then shows an **origin** selector, set by default to the origin
  most of your contacts carry; contacts from the other origins are counted and
  set aside, and the panel says how many. When a contact has no MY_DXCC, OpsLog
  derives it from the station callsign.

---

### Tab 5 — Goal: what earns the award

Without a goal, an award is "every reference on the list". A goal says what the
organiser really asks.

**Counting unit** — what one "point" is: a **reference** (the default), a
**reference × band** (the same reference on 20 and 40 m is two), a **reference
× mode** (CW, Phone and Digital counted apart), or both.

**Levels** — the grades of the award, each with a name and a threshold:
Medalla at 35, Placa at 52. A threshold of **0** means the whole list, and a
negative one the list minus that many (the DXCC Honor Roll is "all but nine").
The panel shows each level reached or not.

**Stickers** — endorsement steps: *from* 100, *every* 25, *to* 300 (empty = no
end). The panel shows the next one to reach.

**Requirements** — conditions of completion besides the count. Each row can say:

| Field | Meaning |
|---|---|
| **refs** | These references must all be among the ones counted (EA, EA6, EA8, EA9). |
| **min** | At least this many references (0 = all of them, or all of the group)… |
| **group** | …within this group of the list… |
| **min modes** / **min bands** | …each one held in at least this many mode classes, or on this many bands. |
| **each band** / **each mode** | …and that minimum reached on every one of these bands, or in every one of these classes (5-Band DXCC: 100 on each of five bands). |
| **per group** | …in every group of the list (one per call area, one per region). |
| **label** | The line the panel shows for it. |

The panel lists every requirement as met or not, and what is still missing. A
reference ticked **Required** in the References tab is a requirement too,
without having to write it here. The award is **complete** when every level
asked for and every requirement are met.

---

### Tab 6 — Views: per band, per mode, satellite

The views are what the selector beside the award offers in the panel — *Mixed*,
*CW*, *20M*, *SAT*… — each one recomputing the whole page over the contacts it
keeps. A view can only **narrow** the award: it keeps fewer bands, fewer modes,
a shorter window, never more.

The table has one row per view: its **code**, the **bands**, mode **classes**
(CW, PHONE, DIGITAL), **modes** and **PROP_MODE** it keeps, and a **bar** — the
number wanted on each band or class, for a 5-band view. Three buttons write the
usual rows for you and never touch a view already there:

- **per band** — one view per band the award counts (the HF bands if it does
  not restrict them),
- **per mode** — CW, Phone and Digital,
- **satellite** — contacts with PROP_MODE SAT (or a satellite name).

A *Mixed* view is added with the first generated one. Saving refuses a view on
a band or mode the award itself does not count.

---

### Tab 7 — References: the list to collect

At the top: the **reference count**, then four tools.

- **Apply preset** — a ready-made list (DXCC entities, IOTA islands, French
  departments, US counties…).
- **Load built-in** — replaces the list with the one OpsLog ships for this
  award.
- **Update online** — for awards whose definition carries a download address.
- **Paste / CSV** — one reference per line, comma, semicolon or tab. **Replaces
  the whole list.**

```
CODE,Description,Group,Subgroup,DXCC,From,To
D74,Haute-Savoie,Rhône-Alpes,,227,,
01012,Utasutsu,Hokkaido,,339,,1955-01-14
```

The last two columns are **that reference's** window, in **YYYY-MM-DD** (the
ADIF `YYYYMMDD` is taken too). A day-first date is **refused**: `12/06/1991`
does not mean the same thing on both sides of the Atlantic, and a window six
months out counts contacts nobody made.

On the left, the references with a search box. A reference whose end date has
passed carries a **deleted** badge — it stays in the list, and that is the
point: a contact made while it existed still counts. That is what an end date is
for, rather than a deletion.

On the right, the selected reference:

| Field | What it does |
|---|---|
| **Code** | Its number. Changing it renumbers the reference. |
| **Valid** | Unticked, it is no longer counted. |
| **Description** | Its name — this is what *description* mode searches for. |
| **Group / Subgroup** | To group the display (the prefecture, the region). |
| **DXCC** | The entity it is in, when that qualifies it. |
| **Pattern (regex)** | Its own regex, in *ref regex* mode. In *call parts* mode the field is named **Call parts** and expects `suffix1=D,E`. |
| **Grid** | Its square, when the award works on a position. |
| **Valid from / to** | Its own window. Empty = the award's. |
| **Required** | The award is not complete without this reference (see Goal). |
| **Replaces** | The codes this reference takes a contact away from, when it claims it: Sicily replaces Italy, so a Sicilian contact counts for Sicily and not twice. A code that is not on the list is refused on save. |
| **Claim** | Rows that let the reference claim contacts **itself**, whatever the award's own rule found: a field, then *pattern* (a regex — `^IT9` on `call` for Sicily), *callparts* (`digit=9`, `suffix1=D,E`, see its chapter) or *list* (values to find in that field — a list of callsigns, for instance). Claims are tried after the award's rule and its fallbacks, and a reference you assign by hand still wins over everything. |

---

### Tab 8 — Test: why it does not count

**One callsign.** Type a callsign and it replays **the whole chain** over your
contacts with that station and says where it stopped: out of scope (and which
condition or date exception refused it), empty field, no candidate, ambiguous,
claimed by a reference, reference assigned by hand. Every rule appears in order,
with the value it read and the reference it kept — **with its name**, not only
its code. This one tests the **saved** award: save before you test.

**Whole log.** The button on the right runs the award **as it stands in the
editor, unsaved** over your whole log, and sorts the contacts into four counts:
out of scope, with a reference, without one, ambiguous — plus how many
different references were reached. Click a count to see a few of its
contacts, and click a contact to have it explained as above. The station rule
is not part of either test — it is applied in the Awards panel, which shows the
contacts it set aside. It is the way to
see what a new condition or a new date exception does **before** keeping it.

---

### The foot of the window

**This award**: *Restore* puts this award back the way OpsLog ships it, leaving
the others alone; *Share* exports this award alone, definition and references,
to send to somebody; *Publish to catalog* writes the file meant for OpsLog's own
repository.

**All awards**: *Export all* and *Import* move the whole set. Nothing is
replaced without your agreement — an import that finds a code already present
offers to keep yours, replace it, or put theirs in **as a copy** beside yours.
Before you choose, it shows what replacing would change: the settings that
differ, the references added, removed and changed, or *identical to yours*. It
warns when yours carries your own edits, which a replace loses.

**Saving checks the award** and refuses, with the reason:

- a date not written YYYY-MM-DD,
- a condition with an unknown operator or a broken regex,
- a level higher than the list can ever give,
- a required or replaced code that is not on the list,
- a view on a band or mode the award does not count,
- two date exceptions on the same contacts with different dates.

An **import** is checked the same way, and more strictly still: a key OpsLog
does not know is refused with its exact place in the file
(`awards[0].def.variants[1].treshold: unknown field`), rather than silently
dropped — a misspelt key is an award that counts something its author never
wrote.

**Awards folder** opens the place where every award you create is stored as
JSON.

---

### Step by step: an award from nothing

Take a regional award whose list fits in a file and whose reference is written
in the QTH.

1. **New award**, give it a short code and a name.
2. **Award info**: tick *Valid*, set the organiser's URL, the start date, and
   the **DXCC filter** of the country concerned. Leave bands and modes empty if
   everything counts.
3. **Award type**: `QSOFIELDS`, *Search in field* = `qth`, *Match by* =
   **description**. Add a **fallback search** on `address`, by description too —
   plenty of callbooks fill one or the other.
4. **Confirmation**: tick what the organiser accepts.
5. **References**: *Paste / CSV*, one line per reference. If a reference has
   gone, put its end date in the 7th column rather than leaving it out.
6. **Test → Whole log** before saving: the four counts tell you at once whether
   the rule finds what you expect. Too many *without a reference* usually means
   the wrong field; *ambiguous* ones, two names that overlap.
7. **Save**, then **Test** on a callsign whose answer you know.
8. The Awards panel shows the new one. If contacts are left unassigned, the
   **Missing refs** button lists them.

Two traps that make the next chapter worth reading: a name searched inside a
free-text field has to be a **whole word** (otherwise *Asago* is found inside
*Takaasago*), and when two references match, the longer one wins.

### Worked example — an award with levels, a date exception and a station rule

The kind of rules the Rules and Goal tabs are for — a Spanish-style award:
*"Work the Spanish provinces from Spain. Medalla at 35, Placa at 52. 6 m
contacts only count from 10 July 1992. Repeater contacts do not count."*

1. **From… → One country**: a list award, *Same* = `my_dxcc` already set.
2. **Award type** and **References** as usual: the province code read in STATE,
   the 52 provinces pasted in.
3. **Rules → Conditions**: `prop_mode` `≠` `RPT`.
4. **Rules → Date exceptions**: refs empty, condition `band` `=` `6m`, from
   `1992-07-10`.
5. **Goal → Levels**: *Medalla* 35, *Placa* 0 (0 = the whole list).
6. **Test → Whole log**: the repeater contacts and the 6 m ones before 1992
   fall *out of scope*, each one explained when clicked. (The station rule is
   not part of the test: it is applied in the panel.)
7. Save. The panel shows Medalla and Placa reached or not, and an origin
   selector if your log holds contacts from more than one country, with the
   number of contacts set aside because they were made from elsewhere.

## How matching works

An award scans a **QSO field** (state, QTH, address, notes, …) for a reference,
using one **Match by** mode:

- **code** — the field value *is* the reference (e.g. state = `NY`).
- **description** — the reference's **name** appears in the field (substring,
  space-sensitive — "Hongkong" won't match "Hong Kong").
- **pattern** — the field is tested against a regex.
- **ref regex** — *only* the references that carry a **Pattern** of their own are
  tested. Names are not searched, and the award's own regex is not used either.
  This is the mode for a list whose names are common words: there is no other way
  to stop the automatic name search, because a rule cannot be left empty.
- **call parts** — like *ref regex*, but each reference names a **piece of the
  callsign** instead of carrying a regex. The rule box then takes terms rather
  than a pattern:

  | Rule | Reads as |
  |---|---|
  | `suffix1=D,E` | the first letter after the digits is D or E |
  | `suffix1=G suffix2=A-O` | …and the second is between A and O |
  | `suffix1=X suffix2=P-Z \| suffix1=Z` | either shape counts |
  | `digit=1` | the call's zone digit is 1 |

  Terms written together must all hold; alternatives are separated by `|`. A set
  is a comma list of letters and ranges. This is the mode for a national district
  award — the twenty-four Argentine provinces of **WAA** use it — and the
  award's **DXCC filter** does the work of naming the country, so the rule never
  repeats the prefix. A callsign carrying a prefix designator (`LU/F4BPO`,
  `W1ABC/LU2`) matches nothing: the district it was worked from is unknown.
  Modifiers (`/P`, `/M`, a single trailing letter) are ignored.

Plus a **leading/trailing** strip, a **prefix** prepended to found references, a
**dynamic** mode (any value counts, like POTA), and the **fallback searches**
described below.

**One QSO can count for several references.** A contact always yields *every*
reference its field holds — the value is split on commas and semicolons, so an
n-fer POTA activation logged as `US-6544,US-0680` credits both parks, and a
grid-line VUCC contact credits each grid. There is no "one reference per QSO"
switch — it was never useful.

**Match by `code`** looks up each token of the field in the reference list (so a
partial or multi-value field still resolves), while **`exact match`** requires
the whole field to equal the reference. Use exact match when a substring would
cause false hits.

### Call parts — a district read off the callsign, without a regex

Some national awards are not a field at all: the district is a **letter or a
digit inside the operator's own callsign**. `LU1DAB` is Buenos Aires because the
first suffix letter is D; `LU8EFG` is Buenos Aires too, because it is E.

Written as regular expressions, the twenty-four Argentine provinces were
twenty-four copies of

```
^(?:L[O-W]|A[YZ]|L[2-9])\d+[DE][A-Z]*(?:\/[A-Z0-9]+)?$
```

whose first half the award's DXCC filter already guaranteed and whose tail
guaranteed nothing — twenty-four chances to mistype a preamble, in front of an
operator who never asked to learn regular expressions. Tucumán shipped with no
pattern at all and had therefore never matched a single QSO.

**Where it is written.** Set *Match by* to **call parts** in the Award type tab;
that tab then has nothing more to fill in. Each claim goes on its own
**reference**, in the References tab, in the field that normally holds a regex.

**The language.** Three terms, and nothing else:

| Term | Means |
|---|---|
| `suffix1=D,E` | the FIRST letter after the call-area digits is D or E |
| `suffix2=A-O` | the second letter is in the range A…O |
| `digit=1` | the call-area digit is 1 |

Terms written side by side are ANDed; alternatives are separated by `|` and any
one of them is enough. A set is a comma list of single characters and ranges:

```
suffix1=D,E                  Buenos Aires
suffix1=G suffix2=A-O        Santa Fe
suffix1=X suffix2=P-Z | suffix1=Z    two shapes, either will do
```

**There is no prefix term.** The prefix says which COUNTRY a station is in, and
the award already decides that with its DXCC filter — a QSO outside the entity
never reaches the matcher. What is left to identify is the district, and that is
always in the suffix or the digit.

A claim that cannot be read is refused rather than treated as a regex that
matches nothing: a typo leaves the reference without a pattern, and the editor
says so.

### The five rules to remember

1. **Every regex is case-insensitive.** Award and per-reference patterns match
   regardless of case (log fields are typed however the operator felt) — so
   `\bTok[iy]o\b` catches `TOKYO`, `Tokyo` and even `TOKIO`. Set your own flag
   group (e.g. `(?s)`) to override.

2. **A reference's own `Pattern` is opt-in extra recognition.** On the
   *References* tab each reference has a **Pattern (regex)** field. Fill it to
   recognise a reference by more than its name — spelling variants, or the
   **cities/terms** that imply it. Leave it empty and the reference is matched by
   name only. Example — Jiangsu (China) carries the cities in its own regex:
   `\b(Jiangyin|Wuxi|Suzhou|Nanjing|Changzhou)\b`.

3. **`description` also runs the per-reference regexes** (on the same field).
   A description search looks for the reference *name* **OR** fires each
   reference's own Pattern — so a description award over the QTH/address will
   auto-match your city regexes with no extra rule. (A reference with an empty
   Pattern stays name-only.)

   **The two are OR'd — a regex never replaces the name.** It can only *widen*
   what a reference matches, never narrow it: if the name matches as well, you
   get the reference twice over, and if the name matches the *wrong* reference
   you now have two. That is deliberate — the shipped WABP matches Belgian
   provinces by postal-code regex while the name carries "Antwerpen", and H26
   matches Swiss cantons by city regex while the name carries "Aargau". Both
   would go empty if a regex replaced its name.

   **When the name search is the problem, switch Match by to `ref regex`.** The
   names are then never searched and each reference matches by its own Pattern
   alone — which means every reference you want matched needs one. To force a
   single reference on one contact instead, use the per-QSO override (rule 6).

4. **OR rules are ordered fallbacks (first hit wins).** The **Fallback searches**
   section adds extra searches tried **in order, only while nothing has matched
   yet** — the first that finds a reference wins and the rest are skipped
   (short-circuit, like a chain of *else-if*). So a province already resolved by
   name isn't also re-tagged, possibly differently, by a later city regex.

5. **Scope is checked first — a manual reference does not bypass it.** DXCC
   filter, valid bands / modes / emission and the valid-from/to dates gate every
   QSO before any reference is looked at. A 17 m QSO can't count for an award
   whose valid bands are 80/40/20/15/10 m, even if you assign the reference by
   hand. Widen the award's bands if it *should* count.

> **Tip — Hong Kong / Macau style mismatches:** if the log says "Hong Kong" but
> the reference name is "Hongkong", either fix the name, or give that reference a
> **Pattern** like `\bHong ?Kong\b`. Thanks to rule 3 the pattern now works even
> for a *description* award — no separate rule needed.

### Worked example — Worked All Provinces of China (WAPC)

A custom province award where the log rarely spells the province out (it names a
*city*). The clean setup:

- **Primary:** *Search in* **QTH**, *Match by* **description**.
- **Fallback search:** *Search in* **address**, *Match by* **description**.
- On the *References* tab, give each province a Pattern listing its cities.

Now a QSO is resolved by the province **name** if present, else by a **city**
regex — first in the QTH, then in the address. First hit wins.

## Why doesn't a QSO count? — Test & Missing refs

An award that matches nothing is the hardest thing to debug: the column is just
empty, and you can't tell whether the QSO was out of scope, the field was empty,
the rule looked in the wrong place, or the reference isn't on the list. Two tools
answer that.

### Test a callsign (award editor)

In the **award editor** there's a **Test** box: type a callsign and OpsLog
replays that award's rules against every QSO you have with that station and shows
what happened, step by step — the exact same code path the real matcher uses, so
what you see is what actually runs. For each contact it reports:

- whether the QSO is **in scope** (and, if not, *why* — wrong DXCC, band, mode,
  emission, or outside the valid-from/to dates);
- each rule in turn (**primary**, then **Fallback 1, 2, …**), the **field value**
  it scanned, the **candidates** it produced, which ones were **kept**, and which
  were **rejected** (with the reason — e.g. "not on the reference list");
- rules that were **skipped** because an earlier one already matched;
- any **manual** reference you assigned by hand;
- the final **result** — what the QSO counts for.

This is the fastest way to fix a rule: if the primary scanned the wrong field, or
a candidate was rejected as unlisted, the trace says so directly.

### Missing refs (awards panel)

For an award scoped to a DXCC entity (DDFM, WAS, RAC, WAJA…), the **Missing refs**
view lists contacts that ARE in scope (right DXCC / band / mode / dates) **but
where no reference was found** — so they don't count yet. Sort by a column, tick
the matching contacts, and **assign the reference** to all of them at once (or
click a row to open the QSO and fix the field). Recompute and the fixed contacts
drop off the list. This is how you close the gaps a matcher can't fill on its own
(a French QSO logged without its department, say).

## Live detection & manual refs

- References are detected **live** as you enter a callsign — from the looked-up
  address *and* from the QTH, name, country, comment, note or grid you typed.
- An award can be marked **one reference per QSO** (used by DLD). When several
  references then match the same contact, none is assigned silently — the
  candidates are offered at log time and you pick. Off by default, so an n-fer
  POTA activation still counts every park.
- You can **manually assign** a reference to a QSO (the *Award Refs* tab of the
  QSO editor). It's stored in an ADIF extra (`APP_OPSLOG_AWARDREFS`) so it
  survives export/import — see [[Import and Export ADIF]] — and is honoured
  everywhere (award panel, grid columns, totals). For a list-backed award the
  assigned reference must still be a **valid, listed** reference, and the QSO
  must be **in scope** (rule 5) for it to count. A hand-assigned reference
  **replaces** what the matcher found, so a correction survives the next
  recompute.

## Awards with no ADIF field of their own

Some awards have no field anywhere in ADIF to match on — **WWBOTA** is the usual
example. Set the match field to *none*: nothing is then detected automatically,
and the award counts only the references **you** assign to a contact yourself,
from the QSO's reference editor.

## When two references fit the same contact

A reference list can contain two entries that share a description — two DOKs both
called *Gießen*. Picking one at random would write the wrong one into the log, so
there is an option to **assign none** in that case and list the contact under
*missing references* instead, for you to settle by hand.

## A reference that did not always exist

Each reference can carry a **Valid from / Valid to** window: a QSO only counts
for it if the contact was made inside that window. Leave both empty for a
reference that has always existed, or to fall back on the award's own dates.

Changing a reference's **code** renumbers it — everything else about it is kept,
and the log is refreshed against the new number.

## Confirmations OpsLog has no column for

A **custom confirmation source** lets an award count something OpsLog does not
store in a column of its own. Name any QSO field or ADIF tag:

- `APP_OPSLOG_QSL_RCVD` — a card received through OpsLog.
- a tag a club's list stamped onto your QSOs on import.

Leave the **value** empty and *any* non-empty content confirms — which is what
you want for the OpsLog marker, because it stores a date rather than `Y`/`N`.
Give a comma-separated list to require one of those values instead. A custom
source that names no field confirms nothing.

## Sharing an award

Every award you create is saved as **JSON in the awards folder**, automatically.

- **To share one**: send that file. The editor shows the folder, and marks an
  award as yours rather than shipped.
- **To receive one**: *Import*. Nothing of yours is replaced unless you say so —
  **Import as a copy** installs theirs alongside yours, so you can compare the
  two before deleting either.

### Shipping one in OpsLog itself

For the maintainer: *Export as catalog file* writes the award with the version
beside it, to be pasted over `internal/award/catalog/<code>.json`. A new release
then carries it to everybody — copies nobody has edited upgrade themselves,
edited ones are offered the update.

> Tick **built-in** before shipping an award in the catalog. Left off, a
> *Reset to defaults* on the user's machine **deletes** it — even though you
> shipped it.

## DXCC Challenge

One point per entity per band, confirmed, on **ten** bands. 60 m is not one of
them, which is why the Challenge total is lower than the row above it.

## DXCC Honor Roll

The ARRL’s own threshold: **the top nine entities below the current total** — 331
of 340 today, 332 the day one is added — counted on **confirmed** entities, which
is what the award counts.

Once it is earned a gold badge sits in the status bar and stays there. There is
deliberately no progress bar towards it: that would be a daily reminder of what
is missing, for twenty years, and this page is where progress belongs. **#1
Honor Roll** — the whole list — says so instead of counting higher.

The number moves when confirmations arrive, so it is recomputed after a QSL
download rather than on a timer.
## Reference lists & display

- **Import reference lists** for totals and names.
- Per award, choose what the Recent-QSOs column shows: **reference**, **name**,
  or **both**. Award columns are opt-in per the Columns picker
  ([[Recent QSOs and Filters]]).

## Built-in updates vs your edits

Built-in awards ship with the app, definition **and** reference list. When a
newer version fixes a shipped award (a better fallback chain, a corrected
reference list), OpsLog offers to apply that update — **unless you've edited that
award yourself**, in which case your version is left alone (your work outranks
ours). Awards you created are never touched by updates. So you can freely tune a
built-in award without fear of a future release overwriting it.

## Rescan

**Rescan** re-pulls the logbook and recomputes — it picks up fresh LoTW / QRZ /
eQSL confirmations (see [[QSL Management]]).

---

## RDA — Russian districts

A database of Russian callsigns is **built into OpsLog**, with nothing to
download: each callsign with the district it operates from and, for those that
moved, the **dated periods** it operated from each one.

**Backfill** goes through every contact with a Russian entity and assigns its RDA
reference, using the district the station was in **on the day of the contact**.

For a callsign the database has no history for, OpsLog can assume the current
district. That is true for the great majority — the database records a history
precisely for the callsigns that moved — but it is an **assumption, not a dated
fact**, so it is a choice you make rather than the default.

Where two sources disagree, the comparison list lets you settle each one. The
district you choose is written into the contact — into `CNTY` **and** as its
award reference — so the contact then counts for that district, and the row
leaves the list.


## US counties (CQ USA-CA)

A county award needs a county on every US QSO, and most logs do not have one:
neither the callsign nor the prefix carries it, and few operators send it.

**Settings → US counties** downloads the FCC **ULS** database — every US
amateur licence with its address — and builds a local index of callsign →
county + grid. It is a few hundred megabytes to fetch and takes a few minutes;
once built it works offline and needs no key.

With it downloaded:

- A **new US QSO** gets its county (and grid, if you have none) filled in
  automatically — **only where the field is empty**. A value you or QRZ
  supplied is never overwritten: the ZIP-derived county is about 98 % right and
  the one you logged is usually better.
- **Right-click → Update US county from the ULS database** re-derives the
  county of the selected contacts and **replaces** what is stored. That is the
  deliberate opposite of the automatic pass, and it is the way to correct
  counties already in the log — see the Connecticut note below. Contacts
  outside the US, and callsigns the database does not hold, are left alone.
  The entry only appears once the database is downloaded.
- A **backfill** pass fills county and grid for US QSOs already in the log
  that are missing them. Existing values are kept — only blanks are filled,
  which is what makes it safe to run on the whole log.

### Connecticut

Connecticut **abolished its eight counties** for statistical purposes in 2022;
the Census Bureau replaced them with nine **planning regions**. CQ USA-CA still
uses the old county names, so OpsLog maps a Connecticut address back to its
legal county.

If your database was built by an older OpsLog, the Settings panel says so and
offers a refresh — a download date alone cannot show it, because a database
fetched yesterday by an older version still holds the wrong Connecticut
counties. After refreshing, use the right-click update on your CT contacts.
