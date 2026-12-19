# QSL Labels

> 🇫🇷 Cette page en français : **[Étiquettes QSL](QSL-Labels-fr)**

**Tools → Print QSL labels.** Find the cards you owe, put them in a queue, and
print the labels when there are enough of them to be worth a sheet.

The design of the labels themselves is a separate page:
**[[QSL Card Designer]]** for cards, and the Label Designer
(**Tools → Label Designer**) for the stickers described here.

---

## The idea: a queue, not a print button

Answering QSL cards is never one sitting. The cards arrive over weeks, you work
through a handful at a time, and label stock is sold by the sheet — a sheet
printed half full is half a sheet in the bin.

So OpsLog does not print what you have ticked. You push contacts into a
**print queue**, and the queue waits. It survives closing the window, closing
OpsLog and going to bed. It is the pile of cards on your desk, in software.

The screen is the work, left to right:

| | |
|---|---|
| **Left** | the contacts — search, tick, push |
| **Right** | the queue — every label that will come out of the printer, in printing order |

---

## 1. Find the cards

Two filters, and the second one is the point.

| QSL sent | QSL received | What you get |
|---|---|---|
| **R** — requested | any | the usual worklist: somebody asked for a card |
| **N** — not sent | **Y** — received | **the cards you owe**: somebody posted one and you have not answered |
| any | any | everything, for reprinting something already sent |

> An empty status counts as **N**. A contact nobody ever touched carries no
> status at all, and most of a log is those.

The callsign box narrows to one station — a common session of its own.

### Ticking takes the whole station

Tick ZD9BV and all of its contacts are ticked. A card carries the contacts you
had with one operator, so picking the station and then hunting for its other
four QSOs is work the program should not be asking for.

A contact already waiting in the queue shows **a dot before its callsign**.

---

## 2. Choose what deserves a line on the card

The problem is 348 QSOs with K3LR. A contest log holds the same station dozens
of times — same band, same mode, a different weekend — and confirming every one
is paper, postage and an afternoon spent on contacts that say nothing new.

Two checkboxes in the toolbar, both off by default:

| | |
|---|---|
| **One per band** | one contact per band with a station, however many times you worked it there |
| **One per mode** | one contact per mode |
| **both** | one contact per band *and* mode — 20 m CW once, 20 m SSB once |
| **neither** | everything you ticked. You ticked four, you meant four. |

When several contacts are the same, **Keep the first** or **Keep the last**
decides which survives. First is the default: the contact that was new.

> **The queue counts.** A station already queued on 20 m does not gain a second
> 20 m label because you ticked another 20 m contact tonight. The pile on your
> desk is one pile, not one per sitting.

A line under the toolbar says what the push actually did — queued, already
waiting, dropped by the rules. A button that takes four contacts and queues one
would otherwise look broken.

---

## 3. The queue

| | |
|---|---|
| **Direct — first in, first out** | the order the envelopes were opened |
| **Bureau — alphabetical** | sorted by the callsign on the front of the card |

Your choice is remembered: answering the bureau is how you work, not a decision
about tonight.

> **Alphabetical sorts by the MANAGER**, not by the station worked. The bureau
> piles cards by the callsign written on them, so a ZD9 card routed via a German
> manager is handed over under **G**. Sorting it under Z would look tidy on
> screen and put it in the wrong pile.

Hover a label in the queue for a cross that takes it out. The bin icon empties
the queue — it asks first, because there is no history to recover a queue from
and it can be weeks of work.

---

## 4. Reading the "via" field

This is the part that decides everything else, and it is the part nobody can
standardise. ADIF defines nothing about the contents of `QSL_VIA`, so thirty
years of loggers have filled it with whatever the DX station said on the air.

OpsLog reads it for two answers: **who the card is addressed to**, and **how it
travels**.

| The field says | Manager | Route |
|---|---|---|
| `N4GNR` | N4GNR | Direct *(assumed)* |
| `VIA BURO N4GNR` | N4GNR | Bureau |
| `DIRECT ONLY F4BPO` | F4BPO | Direct |
| `BURO` | — | Bureau |
| `via LoTW`, `OQRS` | — | No paper |
| `DIR VIA N4GNR, NO BURO` | N4GNR | Direct |
| `5US` | — | Direct |
| `Self Addressed Envelop + 3 US$…` | — | Direct |
| `see qrz` | — | Direct *(assumed)* |

The rules behind that table, and why each one exists:

- **Nothing said means direct.** A card put in the bureau box that was wanted
  direct never arrives; a direct card that could have gone by bureau costs a
  stamp. The two mistakes do not cost the same, so the safe one wins. An
  assumed route is shown *in italics and in grey* — the column never looks more
  certain than the field it came from.
- **Direct beats bureau** when a field names both, for the same reason.
- **Before assuming, the contact is asked.** When the field names no route,
  OpsLog looks at how the station's own card came in (QSL received via), then
  at how yours was already sent (QSL sent via): `B` is Bureau, `D` is Direct.
  Only when both are empty is direct assumed. A route shown in normal orange
  was read somewhere; grey italics means nothing said it.
- **Online services are tags, not the route.** LoTW, OQRS, Club Log or eQSL
  named in the field appear as small tags beside the route. With no manager
  and no route word, they alone make the route *No paper*.
- **You have the last word.** *Default route* (Direct or Bureau, above the
  table) is used when nothing says anything. A click on a route switches it
  between Direct and Bureau — on every ticked row if the row is ticked — and
  shows it underlined; a right-click goes back to what the field says. The
  choice is kept until the label is printed and marked sent, and only then
  written to QSL sent via.
- **A refusal is not a route.** "NO BURO" must not file the card in the box the
  station just said not to use.
- **The first callsign is the manager.** `N4GNR (ex W1XYZ)` is a card to N4GNR.
- **A station is not its own manager.** `via W1AW` on a W1AW contact names
  nobody — you already have that address.
- **Money is not a callsign.** `5US` is five US dollars for return postage. It
  has letters and a digit and would pass for a station, and once did: a card
  came out addressed *Via 5US*. What it says is "direct, and here is the
  postage".
- **`QRZ` is not "answered online".** "see qrz" is an address pointer. Reading
  it as electronic would quietly drop a card you meant to print.
- **A field it cannot read says so** and shows the raw text in orange. A wrong
  manager is a card posted to a stranger.

### The columns that follow from it

| Column | What it shows |
|---|---|
| **Via** | the manager, extracted — not the raw field. Hover for the raw text. |
| **Route** | Direct, Bureau or No paper. Grey italics = assumed, not stated. |
| **Country** | the **addressee's** entity — the country of the envelope, not of the station |
| **QRZ** | opens the **addressee's** page. A direct card needs *their* address. |

---

## 5. Print

Pick a template, press **Print**. OpsLog builds a PDF — one page per label, at
the exact size of the stock — and opens it in your system viewer, where you
print it.

**How many contacts fit on one label** is a property of the design: the number
of rows in its QSO table. A station with more contacts than the table holds
gets a **second label** rather than a truncated one — the card has to show the
contacts it confirms.

The right-hand side draws the first sixty labels so you can check the layout.
The print itself is never capped.

---

## 6. What gets written to your log, and when

Nothing, until you say so.

The run ends with **one question**: *mark these contacts QSL sent and take them
out of the queue?* Answer yes and OpsLog writes, for every contact printed:

| Field | Value |
|---|---|
| `QSL_SENT` | `Y` |
| `QSL_SENT_DATE` | today |
| `QSL_SENT_VIA` | `B` for bureau, `D` for direct |

`QSL_SENT_VIA` is the ADIF code for *how it went*. It is **not** the manager —
that is `QSL_VIA` and it is already on the contact.

> **Why at printing and not at queueing.** Some programs stamp the flag when
> the contact enters the queue. One restart later, your log claims "sent" about
> cards still sitting in a tray. The queue is an intention; the printed label is
> the commitment.

Answer **no** and nothing changes — not the log, not the queue. The PDF opened
in a viewer and the printer may still refuse it, run out of labels or chew the
sheet, so you can simply print again.

A green line confirms what was written: *QSL sent on 20261025 — 12 by bureau,
5 direct.*

---

## 7. Writing the label text

In the Label Designer, a text element can carry variables:

| Variable | |
|---|---|
| `<CALL>` | the station worked |
| `<VIA>` | **the manager**, extracted from the via field — empty when there is none |
| `<VIARAW>` | the via field verbatim, if you really want it |
| `<MYCALL>`, `<MYNAME>`, … | your own station, from the active profile |

### Square brackets, and why your old template needs them

A word that only exists for a variable must disappear with it. Write:

```
To: <CALL>[ Via <VIA>]
```

The bracketed part is dropped whole when every variable inside it is empty. A
station with no manager prints **To: 4S7AB**, not *To: 4S7AB Via* with a
dangling word.

> If a template made before this rule prints a lonely "Via", open it in the
> Label Designer and put the brackets in. Nothing migrates it for you — it is
> your design, and you may have positioned things around it.

---

## 8. Sharing a label with another operator

A design is tied to the **roll** it was drawn for — its size and its
unprintable margins — and that roll is a separate entry, because one roll
carries many designs. Which is why a design cannot simply be copied: on
another machine the roll it points at is a different one, or none.

So the **Download** icon on a design in the Label Designer writes a single
`.oplabel` file containing **both**: the design and the roll it needs, margins
included — your own corrections to them among them.

The **Import** button beside *New QSO* / *New address* reads one back, and
looks for the roll before it looks at the design:

1. a roll of yours with the **same name** (a part number: DK-11201 is DK-11201
   on anybody's desk), else
2. one with the **same geometry**, so a roll named in another language is
   matched rather than duplicated, else
3. the roll is **created** — and the line under the toolbar tells you so.

An import is always a **new** design, never an overwrite: a file arrives from
somewhere else, and you have no way of knowing what it would land on. A name
you already use gets a number after it.

> This is how the catalogue grows. If you have drawn a label for a printer or
> a roll that OpsLog does not ship, export it and send it in — it can go in
> the next version for everybody.

---

## Current limits

- **Sheets of labels (A4).** For an office printer, tick *Sheet of several
  labels* in the label size editor and give the columns and rows (2 × 7 for
  14 labels), the sheet size (210 × 297 for A4), the distance from the top and
  left edges to the first label, and the gaps between labels. *Label size from
  the sheet* computes the label width and height from those figures. When
  printing, the box next to *Print* says which label of the first sheet to
  start on, so a part-used sheet is not wasted. Print the PDF at **actual size
  (100 %)**, never "fit to page", or the labels drift off their stickers.
- **No address labels yet.** The envelope side — routing, fetching addresses,
  return-address labels — is not built. The QRZ badge is the stopgap.
- **Nothing is uploaded.** This is paper. LoTW, eQSL and the rest live in
  **[[QSL Management]]**.

---

## See also

- **[[QSL Management]]** — confirmations, uploads and downloads
- **[[QSL Card Designer]]** — designing the card itself
- **[[Recent QSOs and Filters]]** — finding contacts in the log
