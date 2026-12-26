# The Dash · 破折號

2026 · © xxeye · https://xxeye.github.io/rights/

The internet says lots of em dashes means a machine wrote it. This detector takes that literally, using 2026’s first-time PyPI package descriptions (4.89 per 1,000 words) as what “machine” looks like; anything above is judged machine. Tristram Shandy, Dickinson, Jane Eyre and Moby-Dick come out machine. Judged human: Pride and Prejudice, and Frankenstein, a novel about making a person. Cut into 400-word passages, one Austen passage in three is wrongly flagged.

Web: a detector room where texts stream into a red reading head. E-ink: a specimen sheet of em dashes.

To use: Drag the red line to change the threshold; hover for readings; type or paste a text to add a row for yourself (computed on your device only).

## In the picture

A specimen sheet of dashes. The length of each bar is how many em dashes a text uses per 1,000 words. The words are gone, only the — is left. The thin strip above each row is the whole text from first word to last, darker where dashes are denser. (PyPI counts — only; Project Gutenberg’s plain texts also count --.)

On the shelf, 1759–1896: Tristram Shandy, Pride and Prejudice, Frankenstein, Jane Eyre, Moby-Dick, Dickinson’s poems. Below, PyPI package descriptions by year of first upload, 2006–2026: the share using — goes from 0% to 41.8% in 2026.

Each text is stamped machine or human; “model” marks the 2026 row, which is what the detector takes “machine” to look like. The detection line, 4.89, is the average of 2026’s descriptions.

The detector: people online say that many em dashes mean a machine wrote it. Taking that literally, anything fonder of dashes than 2026’s first-time PyPI descriptions is judged machine. Judged machine: Sterne, Brontë, Melville, Dickinson. Judged human: Austen and Mary Shelley, a novel about making a person included.

What the numbers say and don’t: this measures dashes, not who wrote. A fifth of the 4.89 comes from ten projects; among descriptions over 200 words, half have fewer than 0.36 per 1,000. A dash is not evidence.

Right column, tested passage by passage: books cut into 400-word passages, each PyPI project one passage (50 words or more). The shorter the passage, the easier it is to accuse the innocent. Dickinson’s editors in the 1890s replaced many of the dashes in her manuscripts with ordinary punctuation.

## Data label

- Real data: word counts and the position of every dash (— and --) in six Project Gutenberg classics; 4,000 projects sampled from PyPI’s 975,782: words in the latest description, position of every —, year of first upload
- Simulated: nothing simulated. Taking PyPI 2026’s average as the detection line is this detector’s assumption; 28 words a second and the starting point are display settings
- Licence: the Gutenberg works are public domain in the USA, only measured positions and rates are used, no text; for PyPI only years, word counts and positions, no package names
- Retrieved: GITenberg and the PyPI API, 2026-12-23
- Shows: em dashes per 1,000 words in each text, where they fall, the share of projects using at least one — each year, the share judged machine when cut into passages
- Doesn’t show: who wrote it (templates, typesetting and translation tools all produce —); Dickinson’s own usage (the 1890s editions changed her punctuation); rates for PyPI’s small early samples are unstable

## 中文

網路上說，破折號多就是 AI 寫的。這台偵測器照這個說法，拿 2026 年第一次上傳的 PyPI 套件說明（每千字 4.89 個）當「機器」的樣子，比它多就判成機器。《項狄傳》、狄金生、《簡愛》、《白鯨記》判成機器；判成人寫的是《傲慢與偏見》和《科學怪人》，一本講怎麼造人的小說。切成 400 字一段送檢，三段奧斯汀就有一段被冤枉。

網頁：Canvas 2D，深色的偵測室：每列右邊一條正在被讀的文字，一個字一點、破折號一槓，從右往左流進紅色讀頭、讀過就擦掉，讀到的破折號飛到左邊只看最近 400 字的指針上；短短一段碰到兩個破折號就「短判：機器」。紅線可拖，滑過看讀數，直接打字或貼上一段文字會多出一列「你」（只在你的電腦上算）。電子書：一張破折號字樣表，16 階灰，Bayer 抖動，決定性

- 真實資料：古騰堡六本經典的總字數與每個破折號的位置（— 與 --）；PyPI 名冊 975,782 個專案中抽 4,000 個，最新版說明的字數、每個 — 的位置、第一次上傳的年份
- 模擬：沒有模擬。偵測線取 PyPI 2026 的平均是這台偵測器的假設；網頁每秒讀 28 字、從哪裡開始讀是展示設定
- 授權：古騰堡作品在美國為公有領域，只用數出來的位置與比率、不轉載內文；PyPI 只存年份、字數、位置，不存任何套件名稱
- 取得：GITenberg 與 PyPI API，2026-12-23
- 說明了：每份文字每千字幾個破折號、破折號在全文哪裡、每年至少用一個 — 的專案比例、切成一段一段時被判成機器的比例
- 沒說明：是誰寫的（樣板、排版、翻譯工具都會產生 —）；狄金生本人的用量（1890 年代編本改過標點）；PyPI 早年小樣本的比率不穩

## Sources · 來源

- Project Gutenberg texts #1079, #1342, #84, #1260, #2701, #12242 — public domain in the USA, measurements only  
  https://www.gutenberg.org/
- Python Package Index — measurements only  
  https://pypi.org/

Each dataset keeps its own licence and is not covered by this site’s “all rights reserved”.  
各資料保留自己的授權，不在本站「保留所有權利」的範圍內。
