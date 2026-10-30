# If OpsLog feels slow

> 🇫🇷 Cette page en français : **[Si OpsLog est lent](Performance-fr)**

OpsLog draws what you ask it to draw, and the three lists below are where
almost all of that work happens. A station that feels heavy is usually one
holding thousands of rows it is never going to read.

Nothing here is a repair. These are the dials, and the right setting is a fact
about **your** machine — an old laptop and a contest desktop do not want the
same numbers.

## The three dials, in the order worth trying

### 1. Recent QSOs — the **Max** box

Bottom right of the Recent QSOs list, next to *Columns*. It is the number of
QSOs loaded into the grid, **500** out of the box.

Set it to **100**.

The grid is the one part of the window that is redrawn whenever anything in the
log changes — a QSO logged, a confirmation imported, an award recomputed. Five
hundred rows of thirty columns is a lot of work for a list whose first ten lines
are the ones you actually look at. Nothing is lost: the **filter** searches the
whole log regardless of this number, and so does the filtered ADIF export.

> The warning *“Limit reached — raise Max to see more”* appears when the list is
> full and the log holds more. That is the box telling you it is doing its job.

### 2. The DX cluster — lifetime and list size

**Settings → DX Cluster**, two settings side by side:

| Setting | Default | Try |
|---|---|---|
| **Spot lifetime** | keep | **15 minutes** |
| **Spots kept** | 1000 | **2500**, or **500** if it still drags |

They decide the same thing from two ends: whichever runs out first removes the
spot. On a busy evening a thousand spots arrive in a couple of minutes, so a
lifetime alone never gets the chance to expire anything — that is why there are
two.

Why it matters more than the row count suggests: **every spot is matched against
your log** — worked or not, this band, this mode, this slot, new entity, new
Challenge slot — and against every alert rule you have written. Spots you are
never going to click are spots you are paying for.

A fifteen-minute lifetime is also better *operating*: a spot from forty minutes
ago is a station that has almost certainly gone.

### 3. FT decodes — decodes kept

**Settings → DXHunter → “Decodes kept in the panel”**, **2000** out of the box.

Set it to **500**.

Anything older than half an hour is dropped already, so this is about the
*height* of a busy half hour, not about losing history. On a crowded evening
with two or three decoders running, the number in this box is the number of rows
the panel lays out, resolves a status for and works a distance out — every
fifteen seconds, as the next period lands.

**This one is honest about itself:** the decodes table draws every row it holds,
so a large number costs real time *on any machine*. See
[What is known to be heavy](#what-is-known-to-be-heavy) below.

## Then, in rough order of what it buys you

- **Close the panes you are not watching.** The Main view can show up to ten
  panels and each one keeps working while it is on screen — a map redraws, a
  globe repaints, a band map re-lays-out. Two or three panes is a fast window;
  ten is not.
- **Use the cluster filters.** They are not only about what you want to see:
  a filtered-out spot is a row that is not drawn. Bands, modes, continents and
  *Only what I chase* all cut the same list.
- **On the band map, the two pills: _Hide FTx_ and _Only what I chase_.** The
  digital segments carry more spots than the rest of the band put together.
- **Turn off the antenna beam on the map** — *Settings → General → “Show the
  antenna beam heading on the Main map”*. The lobe is redrawn as the map moves;
  on a slow graphics chip it is the most expensive thing on that map.
- **The grey line** (the day/night terminator, in each map’s own menu) is
  recomputed as the map pans and zooms. Pretty, and not free.
- **A local logbook beats a remote one.** With the QSOs in a shared MySQL across
  the internet, the pauses are the *network*, not the interface: logging a QSO,
  opening the awards page and enriching cluster spots all wait on round trips.
  A local SQLite file answers in microseconds. See
  [[Profiles and Databases]].
- **Settings → General** holds the optional helpers — Super Check Partial, the
  PSK Reporter panel, POTA and SOTA chasing. Each is useful and each one costs;
  turn off the ones you do not use.

## What is known to be heavy

Said plainly, because a wiki page that only tells you to turn things down is
hiding something.

**The FT decodes table has no row virtualisation.** It builds every row it holds
into the page, unlike the QSO grid, which only ever builds the rows you can see.
At 2000 decodes that is tens of thousands of elements, re-laid-out every period
— which is why a very fast machine still drags there, and why the default is
worth lowering even when nothing else is.

If you hit something else that is slow, the log file is worth sending (**Help →
Send log to F4BPO**, or Settings for its path): a slow *start-up* and a slow
*window* have nothing in common, and the log separates them.

## Related

[[Recent QSOs and Filters]] · [[DX Cluster and Spots]] ·
[[Digital Modes and GridTracker]] · [[Profiles and Databases]] ·
[[Troubleshooting]]
