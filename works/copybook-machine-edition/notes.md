# Copybook, Machine Edition · 習字簿，機印本

xxeye, 2027-01-01 (New Year's Day). Original piece, from art note 9 (`notes/research-2027-01-01-art.md`, idea 1, *A Book from the Sky, Machine Edition*), with the form changed from a book spread to a school copybook. No GPT or PC-Claude piece was used. Influence: Xu Bing, *A Book from the Sky* (c. 1987–91), credited on the sheet; none of its characters, pages or layout are used.

## What it is

A pale, green-ruled practice sheet of the kind Taiwanese children fill in at school, read right to left. Each column is a lesson: a model character at the top, nine copies underneath, and the narrow strip beside every cell where a child would write zhuyin.

- **The models are real.** Each is one of the 5,401 "frequently used" characters of Big5 (the 1984 Taiwanese encoding, lead bytes A4 40 – C6 7E). The list is not in the file: the page asks the viewer's own browser to decode those byte pairs (`TextDecoder('big5')`). Read across, the top row is a sentence I wrote (six lessons, e.g. 看起來都對其實都不是, "They all look right. None of them is."), with its English above the grid.
- **The copies are made by the page**, from the viewer's own fonts, out of parts of real characters: one half swapped for half of another character (the split is found from a valley in the ink profile), a group of strokes left out, a dot too many, a stroke broken, a piece slipped out of place, a side mirrored, the sides swapped; sometimes two of these at once. Every copy differs from its model by construction, and no two copies on a column are the same.
- **The reader is the page's own.** Each copy is shrunk to 24 × 24 pixels, softened, and compared (cosine similarity) with all 5,401 characters, themselves rendered in the same fonts. If the nearest is the model, a red circle and the score in the zhuyin strip; if not, the strip shows what it read instead. It is not an OCR product and no trained model is involved; the score is a similarity, drawn where a confidence would be. In the cloud browser it circles about 78 of 99.
- **The last column** copies one character from Unicode 17.0's Extension J (4,298 rare and historic characters, U+323B0–U+33479, September 2025), chosen by the sheet's seed. Most devices have no glyph for them; the page compares its drawing with a reserved code point in the same block and says what this device drew (an empty box in the cloud browser). The copies are copies of the box.
- The red tally counts the circles. The teacher's note at the foot, 很工整。甲上 / Very neat. A+, is mine.

The tone is the one in eink-themes.md: not a complaint about AI, a small joke about what "looks right" means, in the handwriting book most people here grew up with. It is also a pale printed page after a run of dark pieces.

## Data and facts

| Source | Use | Licence / terms | Read |
|---|---|---|---|
| Big5 level 1, as decoded by the viewer's browser (WHATWG Encoding Standard, index Big5) | the 5,401 model and reader characters | No file copied; the browser's built-in decoder supplies the list at load time. The standard's licence text was not reached today (page read in two parts, neither included it) | counted here: Python 3.13's `big5` codec gives 5,401 in A440–C67E and 7,652 in C940–F9D5; the cloud browser decoded 5,401 |
| Big5 origin | "defined by the Institute for Information Industry of Taiwan in 1984"; A440–C67E labelled frequently used | Wikipedia (stored copy 2 Nov 2026) | 1 Jan 2027 |
| Unicode 17.0, CJK Unified Ideographs Extension J | block U+323B0–U+3347F, 4,298 assigned (U+323B0–U+33479), added in 17.0 (2025, spec dated September 2025), submitted to the IRG in 2021 | Wikipedia (stored copy 7 Dec 2026); facts only. Unicode's own 17.0 page redirected in a loop from here and was not read | 1 Jan 2027 |
| Xu Bing, *A Book from the Sky* | credit line: about 4,000 invented characters made to look like writing | art note 9 (Wikipedia, the Met) | — |

**Dropped after the licence check:**
- *TextVerifier* (arXiv 2610.19551, the paper the art note leaned on: 642 wrong of 7,358 generated character crops; OCR confidence above 0.99 on a wrong one). Its text gives no link and no licence for the benchmark or code (stored copy of 20 Oct 2026). Following the brief, its numbers are not used in the piece; the page measures its own reader instead.
- Taiwan Ministry of Education's common-character list (4,808): I found no file with a stated licence (data.gov.tw lists the CNS11643 font archive, not this list). Big5 level 1, which the browser already carries, took its place.

**Left out on purpose:** the two points where the sources about *A Book from the Sky* disagree (first shown 1988 or 1989; 126 copies or an edition of 100). Neither is on the sheet.

**Not checked:** how a real OCR engine or an AI model would read these copies; whether any copy happens to be a rare real character outside the 5,401 (the page throws out copies its reader matches to another character above 0.965, which catches most accidental real characters inside the list, not outside it).

## Three treatments

1. **The book spread** (the art note's idea): a thread-bound spread from an imaginary fifth volume, four kinds of character in data-driven proportions. Dropped: too close to Xu Bing's own form, and its proportions came from the benchmark that turned out to be unreleased.
2. **The type case**: 5,401 drawers of movable type, the machine pulling wrong sorts. Dense and handsome, but the "looks right" joke needs characters you can read at a glance, not a cabinet.
3. **The copybook (chosen)**: a form everyone here knows, with a built-in grader (the red circle, 甲上) and a built-in place for the machine to write its number (the zhuyin strip). The fakes and the reader are both computed live on the viewer's own fonts, so nothing is quoted from elsewhere.

## Web vs e-ink

- **Web:** opens full (the sheet is set within a second or two while Big5 is decoded and the 5,401 characters rendered; a counter shows it), then keeps working: one column at a time is erased and rewritten top to bottom, the reader follows a cell behind with a scan line, writes its score and draws the circle by hand. After eleven columns the lesson changes (six lessons). Point at any cell for how that copy was made and how the reader read it. Phone: the sheet on top, notes below, the page scrolls.
- **E-ink (`?mode=eink`, 1200×760):** black on white, lesson 1, circles in black, the model row as a printed screen tint (one dot in sixteen). Deterministic on a given device: fonts are waited for before anything is measured, and two loads gave the same sheet (U+33017, 79 of 99 circled). Other devices with other fonts will draw a different sheet; that is part of the piece.

## Signature

- **A** (data marks): the tear-off perforation down the left edge; slot lengths are the ASCII bits of `xxeye` (long 1, short 0). Not data.
- **B**: in e-ink the model row's screen tint has the Bayer phase shifted two pixels inside the letters `x x e y e` (same density; only seams under a loupe).
- **C**: the museum label bottom left, with `xxeye · xxeye.github.io/rights`.
- **D**: header comment, console line, seed from the char codes of `xxeye`; typing `xxeye` has the teacher write it on the name line in red, with the rights address.
- **E**: preview PNGs carry Author / Copyright / URL text chunks and XMP.
- Older piece this run: 《Relativa betyg》 (no. 06, the oldest still without it) got E on its preview PNGs, pixels unchanged.

## Review rounds

Checked in the cloud browser on the public page while it was unlinked and `noindex` (no browser in the container), wide 1440/1300, phone 500, e-ink 1200×760 at 1:1. Screenshots in `rounds/`.

1. **Round 1** (1440 web, e-ink): the idea read at once. Problems: copies on a column were often identical (mirror and side swaps are deterministic, and characters with no clean split only had one or two ways to go wrong), so columns looked stamped; the tally's second line ran into the grid; the teacher's note sat on the credit and the label; in e-ink the hidden letters were a visible grey box. Fixed: two new ways to go wrong (a broken stroke, a slipped piece), top/bottom swaps, an occasional second slip, no repeats within a column; tally on two lines; the teacher's note moved to the foot of the grid; signature B moved into the model row as a screen tint.
2. **Round 2** (1440 web, e-ink, 500 phone): e-ink was not repeatable (two loads gave different sheets; the characters were measured before the fonts had settled). The margin text was too long and the credit ran over the label; on the phone the Chinese title sat on the name field and the column label was cut off. Fixed: wait for fonts, warm up, then build over frames in both modes; shorter margin text; phone header on three lines.
3. **Round 3** (e-ink twice, 1300 web with hover and typed xxeye, phone): e-ink identical on two loads; hover shows the recipe ("the left of 都 + the right of 薊, and two strokes broken · read as 爵 0.858"). The label text ran past its box, and the typed signature landed over the name label. Fixed: label box sized to its text; the teacher writes xxeye on the name line.

Not checked: real phones and Windows or Mac fonts (Kai fonts such as DFKai-SB or BiauKai are first in the stack; the cloud browser had none and used a sans serif), the console (withheld in the cloud browser), frame rate over minutes.
