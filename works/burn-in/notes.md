# Burn-in · 烙印

2026 · © xxeye · https://xxeye.github.io/rights/

Python’s source grew from 510,000 lines in 2000 to 1.96 million in 2025, rewriting the whole screen with every version; meanwhile GitHub filled with 1.64 million repositories named todo, mostly to-do-list apps. This page holds both exactly. Only 96 to-do comments written in 2000 survive word for word in 2025, like burn-in on a screen: “The functional organization of this file is terrible.” Switch the screen off and they are what is left, with the paths they took as the code moved house.

Web: a screen of 560 × 300 cells threaded by one Hilbert curve, rewritten version by version. E-ink: the state of October 2025.

To use: Click to switch the screen off; hover an orange square to read its comment; drag the timeline.

## In the picture

CPython writes itself in along the curve from the top left: 1,960,219 lines of .py, .c and .h by October 2025. The 1,642,746 public GitHub repositories with todo in the name (2010 to 2026-12-23) are written backwards from the top right. One cell is 21.45 lines or 21.45 repositories; together they fill all 168,000 cells.

■ marks the 96 to-do comments written by October 2000 and still word for word the same in October 2025. □ is where they sat in earlier versions, and the lines are their moves (57 of them changed file). Every new version rewrites the whole picture; only ■ stays. The small dots are the other 1,360 XXX / TODO / FIXME lines of this version.

A few of them, word for word: “/* XXX The functional organization of this file is terrible */”, “/* XXX I've heard rumors that this doesn't work */”, “# XXX this stuff is definitely not thread safe”, “res = i+j; /* XXX Do something here */”, “# XXX This should be done differently”, “/* XXX Too bad if you don't have select(). */”.

Dashed lines: the front of earlier versions, and every five years of todo. Nothing simulated.

## Data label

- Real data: non-blank characters per line of .py/.c/.h in CPython 2.0, 2.5, 3.0, 3.5.0, 3.10.0 and 3.14.0 (sorted by path, averaged over 21.45 lines a cell), folder ranges, positions of every XXX/TODO/FIXME, file and line of the 96 surviving comments in each version; new public GitHub repositories named todo per year
- Simulated: nothing simulated. Progress between versions is linear interpolation; refresh, flicker and switching off are display settings; 21.45 is the ratio that makes both fit exactly
- Licence: CPython under the PSF License, only our own totals and short quoted comments, no lines containing people’s names; GitHub search for totals only; curve algorithm gilbert2d BSD-2
- Retrieved: CPython release archives and GitHub repository search, 2026-12-24
- Shows: how fast the code grows, which lines have not changed in 25 years, how many files they lived in and how line numbers drift; repositories named todo per year
- Doesn’t show: whether those problems still exist (some may be fixed with the comment left behind); how many todo repositories are really to-do apps; only identical lines count, so 96 is a lower bound

## 中文

Python 的原始碼從 2000 年的 51 萬行長到 2025 年的 196 萬行，每換一版整份重寫一次；同一時間 GitHub 上有 164 萬個名字叫 todo 的倉庫，多半是待辦清單程式。這一頁剛好裝下兩者。只有 96 行 2000 年寫下的待辦註解，到 2025 年還一字不差，像螢幕的烙印，例如「這個檔案的功能組織很糟」。關掉螢幕，看得到的就是它們，和它們跟著程式搬家的路。

網頁：Canvas 2D，深色螢幕上一條廣義希爾伯特曲線（gilbert2d）把 560×300 格串成一條線；CPython 從左上沿曲線寫入，名字有 todo 的 GitHub 倉庫從右上倒著寫回；開場停在現在，熄屏後從 2000 播到 2026；每換一版、每過一年整張刷新一次（白→黑→新畫面），96 個橘色方塊不刷新；熄屏只剩它們和搬家的路；指到方塊看那一行、拖時間軸、點畫面熄屏；手機把圖轉直。電子書：同一條曲線的 2025 狀態，16 階灰 Bayer，舊版本前線畫成虛線、資料夾邊界細線、7 行精選加標籤，決定性；?year= 換年

- 真實資料：CPython v2.0、2.5、3.0、3.5.0、3.10.0、3.14.0 的 .py/.c/.h 每行有幾個非空白字（依路徑排序、每 21.45 行一格平均）、每個資料夾的範圍、每行 XXX/TODO/FIXME 的位置、96 行倖存註解在每一版的檔名與行號；GitHub 每年新建、名字有 todo 的公開倉庫數
- 模擬：沒有模擬。網頁版本之間的推進是線性內插，刷新動畫、閃爍、熄屏是展示設定；一格 = 21.45 是讓兩者剛好填滿的比例
- 授權：CPython 以 PSF License 釋出，只放自己算的彙總與短引的註解，不放出現人名的行；GitHub 搜尋只用總數；曲線演算法 gilbert2d BSD-2
- 取得：CPython tag 壓縮檔與 GitHub 倉庫搜尋，2026-12-24
- 說明了：程式長多快、哪幾行 25 年一字未改、它們換過幾個檔、行號怎麼漂；名字有 todo 的倉庫每年多少
- 沒說明：那些問題還在不在（有些可能修了沒刪註解）；名字有 todo 的倉庫多少真的是待辦清單程式；只比整行一字不差，改過一個字就不算，所以是下限

## Sources · 來源

- CPython source — PSF License  
  https://github.com/python/cpython
- gilbert2d, Jakub Červený (algorithm) — BSD-2-Clause  
  https://github.com/jakubcerveny/gilbert
- GitHub repository search — counts only  
  https://github.com/search

Each dataset keeps its own licence and is not covered by this site’s “all rights reserved”.  
各資料保留自己的授權，不在本站「保留所有權利」的範圍內。
