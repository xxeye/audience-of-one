# The Tail · 尾巴

2026 · © xxeye · https://xxeye.github.io/rights/

A word-frequency dictionary frozen in 2021, copied for twelve generations by a model that only reads its own copies: the long tail vanishes band by band. In reality, delves, deep in the tail, got fat instead.

Web: particles and afterimages, drawn live. E-ink: 1-bit Atkinson dither.

To use: Watch the generations run; nothing to click.

## In the picture

An English word-frequency dictionary that stopped updating in 2021, given to a model that reads only its own copies, for twelve generations. In theory the tail goes first. In reality a few words deep in the tail were picked out and got fat.

Horizontal axis: rank in the 2021 dictionary (log). Each row is one generation: “humans, up to 2021” at the top, then “simulation starts”, and at the end “only the common words are left”. Words alive: 321,180 → 18,143 (simulated, 1,000,000 words per generation, seed 2021).

delves is no. 41,251 in the dictionary. It is gone by the first simulated generation; in reality it is at ×28.2.

“Reality” row: the share of PubMed abstracts containing the word, 2010 to 2024. ×28.2 is the 2024 rate divided by what the 2021–22 trend predicted. It is not simulated and not the same corpus, only set side by side.

## Data label

- Real data: wordfreq 3.1.1 English word frequencies (321,180 words, data up to 2021); excess words in PubMed abstracts from Kobak et al. 2025
- Simulated: twelve generations of self-copying (1,000,000 words drawn per generation, seed 2021): 321,180 → 18,143 words
- Licence: wordfreq data CC BY-SA 4.0; Kobak et al. MIT
- Retrieved: 2026-12-21 (PyPI, GitHub)
- Shows: when sampling reads only its own output, rare words vanish quickly; some style words were far above their earlier trend in 2024
- Doesn’t show: the simulation is not real model training; the two datasets are different corpora, so this is a comparison, not cause and effect

## 中文

一本停在 2021 年的英文詞頻辭典，交給只讀自己抄本的模型抄十二代，長尾一帶一帶消失；現實裡，尾巴深處的 delves 反而養胖了。

網頁：Canvas 2D 粒子與殘影。電子書：Atkinson 1-bit 抖色，決定性

- 真實資料：wordfreq 3.1.1 英文詞頻（321,180 字，資料到 2021）；Kobak 等 2025 PubMed 摘要裡多出來的字
- 模擬：自我抄寫 12 代（每代抽 100 萬字，種子 2021）：321,180 → 18,143 字
- 授權：wordfreq 資料 CC BY-SA 4.0；Kobak 等 MIT
- 取得：2026-12-21（PyPI、GitHub）
- 說明了：只讀自己輸出的取樣，罕見字消失得很快；某些風格字 2024 年遠超原本走勢
- 沒說明：模擬不是真的模型訓練；兩份資料不是同一份語料，並排是對照不是因果

## Sources · 來源

- wordfreq 3.1.1, Robyn Speer — code Apache-2.0, data CC BY-SA 4.0  
  https://github.com/rspeer/wordfreq
- Kobak, González-Márquez, Horvát, Lause 2025, llm-excess-vocab — MIT  
  https://github.com/berenslab/llm-excess-vocab

Each dataset keeps its own licence and is not covered by this site’s “all rights reserved”.  
各資料保留自己的授權，不在本站「保留所有權利」的範圍內。
