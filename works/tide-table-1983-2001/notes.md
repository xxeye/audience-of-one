# Tide Table, Trained on 1983–2001 · 潮汐表，1983–2001 年訓練

xxeye, 2027-01-02. Original piece, from data note 17 (`notes/data-2027-01-01.md`, combination 1, commit ca1eb24). No GPT or PC-Claude piece was used. The brass machine is after NOAA's Tide-Predicting Machine No. 2 ("Old Brass Brains", 1910), as a method only: nothing of its look is copied.

> 中文摘要在最後。English first, Chinese at the end.

## What it is

A tide predictor drawn as a model card. On the left, the prediction machine itself: 37 arms, one per tidal constituent of The Battery, New York, chained end to end from the machine's zero, each turning at its own speed. The pen at the end of the chain draws a dense rosette, like the guilloché on an old certificate; **only its shadow on the horizontal axis is the tide**, read off a ruler in metres. Around it, a toothed ring: 1,278 months of measured sea level since June 1920, one tooth a month, long outward when the month sat above the machine's zero. The training years (1983–2001) are brass, the years after the cutoff red, and the red teeth climb.

The joke is one line: **the shape is right, the place has moved.** The machine gets the timing of every tide to within a couple of minutes, because the moon hasn't changed. Its zero, mean sea level averaged over 1983–2001, is where the sea was then. A faint red copy of the rosette, shifted by the last 12 months' average (+0.132 m), shows the same shape in a different place.

On the right, the card: task, 74 parameters, architecture, zero point, cutoff, next retraining (2029, proposed, on 2002–2020 data), out of scope (storm surge, sea-level rise: NOAA's own user guide), drift, the worst night of 2026, a live prediction for the viewer's moment, the 37 constituents as small turning dials, and the machine's next 72 hours with the SIM red line above it.

Tone: witty and at a distance. No AI company is named; the AI parallel (a model fitted in one window and trusted every day after, with a retrain scheduled on data that already ended) is left to the reader, and the card says where the parallel breaks.

## Three concepts

1. **The brass machine as a diagram** (the data note's idea): pulleys, a summing wire and a pen drawing the curve on a paper tape. Honest and handsome, but a line chart at heart, and close to a museum explainer.
2. **Ask the table**: the tide table as a chat transcript, answering every question with total confidence. Funny, but text on both media and no density; it mocks chatbots more than it shows the sea.
3. **The phasor rosette with a sea-level gear** (chosen): the same arithmetic as the brass machine (a sum of 37 cosines), drawn as rotating arms whose tip engraves a guilloché; the ring makes 107 years of measurements into one object; the offset red copy turns "the datum is stale" into something seen at a glance. It is the boldest of the three and works as a still engraving on e-ink. It also looks and moves unlike the last three pieces (punched tape, copybook, ECG): circular, mechanical, continuous.

## Data (read 2 Jan 2027, about 10:55–11:20 Taipei time)

| Source | Use | Licence / terms | How read |
|---|---|---|---|
| NOAA CO-OPS data API, `monthly_mean`, station 8518750 The Battery NY, datum MSL, metric, GMT | the ring: 1,278 months, Jun 1920 – Nov 2026 | US government: "The information on government servers are in the public domain, unless specifically annotated otherwise" (CO-OPS disclaimers); NOS asks for attribution; raw and recent data may be preliminary | fetch tool (the shell cannot reach the host); values transcribed by the tool in four slices and saved as `data/battery_msl_monthly_1920_2026.csv`. Check: the 228 months of 1983–2001 average −0.0005 m, i.e. zero, as they must if the datum is that epoch's mean; 2017 Feb–Apr and all of 1983, 2025, 2026 match earlier reads |
| NOAA CO-OPS metadata API, `harcon.json`, same station | the 37 arms: amplitude (m), phase (deg, GMT), speed (deg/h) | same | fetch tool (the tool served a stored copy dated 29 Dec 2026); saved as `data/harcon_8518750.csv` |
| NOAA CO-OPS `predictions` hilo, January 2027, datum MSL | only to check this page's machine | same | fetch tool; `data/noaa_pred_hilo_2027-01.csv` |
| NOAA CO-OPS `high_low` observed, 26–28 Nov 2026 | the worst night | same; may be preliminary | fetch tool; `data/noaa_obs_hilo_2026-11-26_28.csv` |
| NOAA NTDE page | "NOAA currently utilizes the 1983-2001 National Tidal Datum Epoch"; next update on 2002–2020 data; "The current proposed release date for new NTDE products is in 2029" | same | fetch tool (stored copy, no date on the page) |
| NOAA NTDE FAQ | "The 19-year period encompasses an 18.6 year astronomical cycle"; "The 2002-2020 NTDE has been adopted"; release in 2029 | same | fetch tool (stored copy 18 Dec 2026) |
| NOAA *What are Harmonic Constituents?* | 37 constituents; h = Ho + Σ fH cos[at + (Vo+u) − κ]; "A year of data is necessary to directly observe all of the 37" | same | fetch tool (stored copy 30 Dec 2026) |
| NOAA *Tide Predictions User Guide* v4 | predictions do not include other influences, such as storm surge and sea-level rise (paraphrased, the tool didn't give the exact sentence) | same | fetch tool |
| Tide-Predicting Machine No. 2 facts (1910, ~2,500 lb, US tables 1912–1965) | the ARCHITECTURE line | from data note 17 (NOAA history pages, Wikipedia); not re-read today | — |

**Correction to data note 17.** The note said every US tide prediction is "fitted on" 1983–2001. What NOAA's pages support is narrower: the datums, including the mean sea level the predictions are measured from, are computed over the 1983–2001 epoch; the harmonic constants come from a station's own data record ("a year of data is necessary … stations which have longer series … use multiple years"), and I did not find which years the Battery's constants use. So the piece calls 1983–2001 the *zero point*, not the training data of the whole model.

Computed here (my arithmetic, Python and the page itself):
- Last 12 months read, Dec 2025 – Nov 2026: mean **+0.132 m** above the zero (December 2026 not yet published; recent months may be preliminary). I used 12 full months so as not to compare a partial year with a full one.
- The next epoch, 2002–2020: mean of NOAA's monthly values **+0.073 m**. If the new datum were this plain average, the retrained zero would start 0.059 m under the last 12 months. NOAA's real datum computation may include adjustments I haven't read, so the card says "averages", not "the new zero will be".
- Months above the zero: 238 of the 299 since the cutoff (80%), 129 of 228 inside the window (57%), 74 of 751 before it (10%).
- Jun–Dec 1920 (7 months, partial): −0.145 m; 1921 (full): −0.174 m. Highest month: Oct 2021, +0.318 m; lowest Jan 1929, −0.462 m.
- A straight line through all 1,278 months: about 3.3 mm a year. My least-squares fit on monthly means, not NOAA's published trend (the trend pages were empty template or "loading" in the copies the tool could reach); it is in these notes only, not on the piece.
- The worst night: 27 Nov 2026, observed high 1.827 m at 02:12 GMT; NOAA's predicted high 0.631 m at 02:29; residual +1.196 m (26 Nov 14:48 was also +0.575 m over its 1.034 m prediction). The data don't say why; I didn't look up the weather, so the piece doesn't claim a storm.

## The machine

My own JavaScript of the standard harmonic method: astronomical arguments (Meeus polynomials for s, h, p, N, p′), Schureman's node factors f and equilibrium arguments u (ξ, ν, ν′, 2ν″, and R for L2), Doodson multipliers for 26 base constituents and compounds for M3, M4, M6, M8, S4, S6, MN4, MS4, MK3, 2MK3, 2SM2. Not NOAA software. **Check against NOAA's January 2027 table: 120 of 120 highs and lows within 2 minutes (mean 0.9) and 1.4 cm (mean 0.5 cm)**; the 26–27 Nov 2026 predictions too. The rosette is sampled every 8 minutes (per-day node factors, speeds in between; the fast sampler agrees with the full calculation to 0.05 mm).

The arms are phasors: each is f·H long and points at V+u−κ. Their x components add up to the predicted height; the y components are the quadrature and mean nothing physical. The piece says so.

## Web vs e-ink

- **Web**: opens full (the plate is computed in a few tens of milliseconds) and moving. The machine runs from the moment you open it at 30 minutes of tide per second, for one lunar month, then comes back to now. The engraving is two lunar months from the start of the current UTC month, brass, with the red copy; the pen leaves a bright trail of the last ~50 machine hours in brass and red. The NOW figure is the real prediction for this second at the Battery, computed in the browser. Hover a tooth: month, value, which set (training / after the cutoff / before), and for Nov 2026 the worst night. Hover a dial: constituent, amplitude, node factor, phase, speed and period. Phone: the ring on top, the card below, the page scrolls.
- **E-ink** (`?mode=eink`, 1200×760): black on white, the machine set to 00:00 GMT, 1 January 2027. January 2027's rosette in firm black lines over February's faint one; the red copy becomes a dotted line; teeth: training years mid grey, after the cutoff black, before 1983 light grey; the not-yet-measured arc is a printed screen tint. Deterministic: no randomness, no clock.

## Signature

- **A**: the blank arc of the ring (Dec 2026 – Dec 2029, not yet measured) carries 40 hollow notches on its inner edge: long = 1, short = 0, the ASCII bits of `xxeye`. They are drawn hollow and grey, apart from the data teeth, and are not data.
- **B**: on e-ink, the screen tint of that blank arc has its Bayer phase shifted by two pixels inside the letters `xxeye` (same density; only seams under a loupe).
- **C**: the museum label at the foot of the card: title, year, "canvas · NOAA CO-OPS data, public domain · xxeye · xxeye.github.io/rights".
- **D**: header comment, meta author/copyright, console line, the seed from the char codes of `xxeye` (kept for the signature; this piece uses no randomness); typing `xxeye` writes `xxeye · xxeye.github.io/rights` in the blank arc for seven seconds.
- **E**: preview PNGs carry Author / Copyright / URL text chunks and XMP.
- Older piece this run: 《黑子 Sunspots》 (no. 07, the oldest without it) got E on its previews (pixels unchanged, in both repos) and, in this repo, D (the public copy already had it).

## What the numbers show and don't

- **Show**: at one gauge, monthly sea level now sits above the average the tide table measures from, and has done so for most months since the cutoff; a fitted harmonic model stays exact about what repeats and says nothing about what drifts; NOAA plans to refit the datum on data that ended in 2020.
- **Don't show**: that the table is "wrong" (it predicts the astronomical tide, as designed, and says it leaves out surge and sea-level rise); that the drift is all climate (monthly means carry weather and ocean variability, and a gauge measures sea level against the land it stands on, which can sink); anything global (one station); that AI models age the same way (tides are physics with fixed periods; language and the world a model describes are not). The AI parallel is a metaphor and the card says so.

## Review rounds

Checked in the cloud browser on the public page while it was unlinked and `noindex` (no browser in the container): wide 1440×900, e-ink 1200×760 at 1:1, phone 500 wide. Screenshots in `rounds/`.

1. **Round 1** (web 1440, e-ink): the idea reads at once; the red copy and the red teeth carry the joke. Problems: the ring ran off the left edge and the left-hand ring labels were off screen; the year-long engraving smeared into a fuzzy disc; the card ran past the bottom and the chart caption sat on the last paragraph; in e-ink the training years and the years after the cutoff were both black. Fixed: smaller ring, labels on the left half moved inside with a backing; engraving shortened to two lunar months at higher contrast; dials in two rows, card text cut; e-ink teeth re-toned (after the cutoff black, training grey, before light grey); a backing under the machine clock.
2. **Round 2** (web 1440, e-ink): fits, but the chart caption still overlapped, the cutoff label sat on the ruler, the legend touched the teeth, and in e-ink the January lines were drawn over the ring labels. Fixed: caption moved, cutoff label under the ruler with a backing, legend moved, ring labels now drawn after the pen each frame; rosette enlarged a little.
3. **Round 3** (phone 500, e-ink twice, web 1600×992 with `xxeye` typed, web 1600×900): on the phone the ring's inside was crowded (three ring labels, the zero labels and the machine clock on top of one another). Fixed: on phones the training/next-window/cutoff labels move into the legend under the ring, the machine clock moves down, and the page now ends at its label instead of a fixed height. Chinese lines split numbers ("1.19 / 6 m"); the wrap now keeps runs of digits and Latin letters whole. E-ink: two loads gave pixel-identical screenshots. Typing `xxeye` writes the signature in the blank arc.

Not checked: real phones (390 px) and tablets, Windows/Mac fonts (Bahnschrift and Consolas are first in the stacks; the cloud browser used its own), the console (withheld in the cloud browser; `node --check` passes and nothing visibly failed), frame rate over minutes, hover tooltips (the cloud browser tool hovers elements, not canvas points; the hit test is the same ring/dial geometry used for drawing).

## 中文摘要

《潮汐表，1983–2001 年訓練》：把紐約巴特里公園（NOAA 8518750 站）的潮汐預報機畫成一張「模型卡」。左邊是預報機本身：37 根旋臂，一根一個分潮，各自用自己的速度轉，首尾相接；筆尖畫出一朵像舊證書防偽紋的玫瑰線，只有它在水平軸上的影子才是潮高。外圈是 1920 年 6 月以來 1,278 個月的實測月平均海面，一個月一根齒，高於零點就往外長：訓練期（1983–2001）是黃銅色，截止之後是紅色，紅齒一路往外爬。笑點一句話：**形狀都對，位置變了。** 預報機對每一次漲退的時間都準到一兩分鐘（月亮沒變），但它的零點是 1983–2001 年的平均海面。淡紅色的複本把玫瑰線往右推了最近 12 個月的平均 +0.132 m：同樣的形狀，換了位置。

資料全是 NOAA（美國政府、公有領域，NOS 要求標出處），2027-01-02 上午重讀；月平均 1983–2001 的 228 個月平均是 −0.0005 m，抄錄對得上。預報機是我照標準調和分析法自己寫的，不是 NOAA 的軟體；拿 NOAA 印好的 2027 年 1 月潮汐表對過，120 次高低潮全部差在 2 分鐘、1.4 公分以內。紅色是模擬（預報加漂移）。看不出：AI 模型也這樣變舊、漂移全是氣候、全球的情形；只有一個潮位站，月平均裡有天氣，潮位站量的是海相對於它腳下的地。
