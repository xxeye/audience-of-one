# 8,388,607 · 八百三十八萬八千六百零七

xxeye, 2026-12-31 (New Year's Eve). Original piece, from data note 16 (`notes/data-2026-12-31.md`, combination 1). No GPT or PC-Claude piece was used.

## What it is

A strip of punched paper tape on a dark desk. Each of its 154 columns is one month of abstract views on bioRxiv (Nov 2013 – Aug 2026), written in binary: a hole is a 1, bit 0 at the bottom, the small holes in the fourth row are feed holes. Most months look like noise. Two columns, May 2020 and October 2022, are punched solid from bit 0 to bit 22: 8,388,607, every bit one, the largest number a signed 24-bit MySQL `MEDIUMINT` can hold. The top row (bit 23, the sign in that type) stays empty until November 2023, after which nine months punch it. Below the tape the same months are hairline bars under a red lid at 8,388,607; the two full months end flat at the lid with a dotted "?" above them, because whatever was really read that month isn't in the data.

At the bottom, the viewer's own clock is a second, shorter tape: Unix time as 32 holes, live, bit 0 blinking every second. The leftmost hole is the sign; it opens at 2,147,483,648 s, 19 January 2038 03:14:08 UTC. Tonight it is 83.76% full.

The point is a small, very ordinary habit: a box sized for the numbers someone expected. The tone is the one from eink-themes.md: no blame, a little wonder that the busiest pandemic month is the one we can't read.

## Data

| Source | Use | Licence / terms | Read |
|---|---|---|---|
| bioRxiv usage statistics, `/usage` monthly (Cold Spring Harbor Laboratory), via the bioRxiv connector | monthly abstract views, 154 months | No data licence stated on the API page; counts only, as facts | 31 Dec 2026 18:53 Taipei. The 154 months add up to the API's own cumulative total at Aug 2026, 677,023,121, so the series is complete and transcribed right (`data/abstract-views.json`) |
| MySQL 8.0 Reference Manual, integer types table | one fact: signed MEDIUMINT max 8,388,607 | Documentation; fact only | via data note 16 (stored copy 2026-10-26); dev.mysql.com was blocked from here, not re-read today |
| Unix time arithmetic | 1,798,761,600 s at 00:00 UTC 1 Jan 2027 = 83.7614% of 2,147,483,647; 4,036.5 days from Taipei midnight to the limit | mine (`date -u -d @1798761600`) | 31 Dec 2026 |

Checked today against the source: both full months are exactly 8,388,607; no other month equals it; months above it: 2023-11, 2023-12, 2024-01, 2024-03, 2024-10, 2024-11 (highest, 9,779,102), 2025-01, 2026-03, 2026-07 (nine).

**Inference, said inside the picture:** that 8,388,607 is a MEDIUMINT ceiling is our reading of the number. bioRxiv states no reason. We also can't tell what the column became after: an unsigned MEDIUMINT (up to 16,777,215) or something wider would both fit the later months.

## Three treatments

1. **The jar.** Months poured as sand into a glass box whose lid is at 2²³ − 1; the two full months pile under the glass and spill sideways as outlines marked "not counted". Readable, but a bar chart in costume.
2. **The punched tape (chosen).** Write each month as the machine would store it. The ceiling stops being a line on a chart and becomes a pattern: two solid columns in a field of noise, and the sign row that stays blank for ten years. The second tape (the clock) is the same object with 32 holes, so tonight's date joins without a new visual language. Boldest of the three, and it suits e-ink (holes are just dots).
3. **The pinned gauge.** An analogue needle dial whose needle pins at full scale twice. Strong gesture, but one object, too little density, and the gallery already has a clock-like piece (Free Since 1959).

Different from the last three pieces (night street, ECG sheet, firework plan): an object on a desk, manila on charcoal, binary as material.

## Web vs e-ink

- **Web:** fills the screen at once; a reader head (amber) walks the tape one month every 0.16 s, starting in 2019 so a full month arrives within two seconds; at a full month it jams and shakes for 2.6 s while the readout says FULL. The clock tape is live. Point at any column for its month, value and bits. Phone: the tape runs down the page, months as rows, bars to the right; the page scrolls.
- **E-ink (`?mode=eink`, 1200×760):** white, the tape as a 4×4 ordered dither, holes black, the lid as a black line; the reader parked on May 2020; the clock fixed at 00:00 UTC 1 Jan 2027 (1,798,761,600). Deterministic.

## Signature

- **A** (data marks): the tape's leader, before Nov 2013, carries five columns punched with the 7-bit ASCII of `x x e y e`. Leader is blank tape in real life, so these columns are not data; the readout labels them LEADER.
- **B**: in e-ink the tape's dither is one Bayer step darker inside the letters `xxeye`.
- **C**: the museum label bottom right, with `xxeye · xxeye.github.io/rights`.
- **D**: header comment, console line, fibre seed from the char codes of `xxeye`, and typing `xxeye` lights the leader and shows the signature in the readout.
- **E**: preview PNGs carry Author / Copyright / URL text chunks.

## Review rounds

Checked in the cloud browser on the public page while it was unlinked and `noindex` (no browser in the container), wide 1440/1600, phone 500, e-ink 1200×760 at 1:1. Screenshots in `rounds/`.

1. **Round 1** (1440 web, e-ink): the piece works at once and the two solid columns read from across the room. Problems: the last two title lines sat on the year ticks and the leader label; the label text ran out of its box; in e-ink the hidden letters (one Bayer step darker) were plainly visible. Fixed: header 196 px × S, leader label under the tape, taller label box.
2. **Round 2** (1440 web, 500 phone, e-ink): the phone layout (tape running down the page) had dropped the why-note, so the inference wasn't stated on phones. Added under the reader. Hidden letters changed to the same grey with the Bayer matrix shifted two pixels inside the letters (same density; seams only under a loupe). In e-ink the two full columns didn't stand out from the other black bars.
3. **Round 3** (1600 web with hover and typed xxeye, e-ink 1:1, phone): a thin frame round each full column on the tape; ordinary bars grey in e-ink, over-the-lid bars black, full ones black with the "?" above. Hover on Feb 2020 gave 7,167,583 and its bits (matches the API); typing xxeye lit the leader. At 1:1 the e-ink letters can't be seen.

Not checked: real phones (390 px), frame rate over minutes, the console (the cloud browser withholds console text), how it looks after midnight (the clock is live and needs no switch).
