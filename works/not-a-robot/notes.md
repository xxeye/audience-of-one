# I'm Not a Robot · 我不是機器人

2026 · © xxeye · https://xxeye.github.io/rights/

The robots.txt at a site’s door is written for machines: the list of names grew from 25 to 216, and the rule is still one line, Disallow: /. This test asks you to select every robot that will obey. The list itself notes that 68 say they will, 12 say they won’t and 134 are unclear, so the verdict after you submit is always “Unclear at this time.” The newer the name, the less clear: 24% in 2024, 82% in 2026.

Web: a picture CAPTCHA of 18 × 12 squares holding the 216 names. E-ink: the same exam paper, marked and handed back.

To use: Pick squares and press Verify, or Skip; drag the time ruler; tick “I’m not a robot”. A humans.txt is hidden at the lower right.

## In the picture

Left: a robots.txt for websites to copy. More and more names, still a single rule. Beside it, an exam that asks people to prove they are not machines. The machines score higher. Dashed lines are names once on the sign and later taken off (21).

The question: “Select all robots that will obey the sign. If there are none, click Skip.” The verdict: “Unclear at this time. Please try again.” 68 say they obey, 12 say they don’t, 134 are unclear, 2 depend on the user. The answers are the list maintainers’ notes (the “respect” field of robots.json), not the crawlers’ own words.

The newer the name, the less clear: the share of each year’s new names marked unclear is 24% in 2024, 61% in 2025, 82% in 2026.

Report card, people and programs (Searles et al. 2023, table 3; people: 1,400 participants; programs: from the literature). Tick box: people 3.1–4.9 s, 71–85%; programs 1.4 s, 100%. Distorted text: people 9–15.3 s, 50–84%; programs under 1 s, 99.8%. Picture grid: people 15–26 s, 81%; programs 17.5 s, 85%.

How often do they come? “Unclear at this time”, 145 times out of 216 names.

Is there a humans.txt next door? About 1,095,680 robots.txt files on GitHub to 22,272 humans.txt: one for every 49.

Names are cut to their first letters and distorted, as texture.

## Data label

- Real data: all 221 versions of ai.robots.txt’s robots.txt (when names were added, 21 removed) and 216 entries of robots.json: whether they obey, type, visit frequency; times and accuracy of people and programs from table 3 of Searles et al. 2023; about 1,095,680 robots.txt and 22,272 humans.txt files on GitHub
- Simulated: the opening, “a program hands it in after 0.9 s with 55 squares”, is illustrative (a random three squares in ten); only the first five letters of names are drawn, distorted; nothing else is simulated
- Licence: ai.robots.txt MIT; the CAPTCHA paper states no licence, figures quoted only and no participant data used; humanstxt.org for its slogan only
- Retrieved: ai.robots.txt 2026-12-23 (commit d63d4aa); GitHub search 2026-12-23
- Shows: how many names are on the sign each day, how many lines the rule has, how the list annotates each name, the share of unclear among each year’s new names
- Doesn’t show: whether crawlers really obey (the notes are the maintainers’, not measurements); how many crawlers there are; people and programs did not sit the same exam (the program figures come from papers it cites)

## 中文

網站門口的 robots.txt 寫給機器看：名字從 25 個長到 216 個，規則始終一行 Disallow: /。這張考卷請你選出所有會遵守的機器人。名單自己註記 68 個說會、12 個說不會、134 個不清楚，所以交卷後的評語永遠是 Unclear at this time.。越新加入的名字越不清楚：2024 年 24%，2026 年 82%。

網頁：Canvas 2D，一張米色的選圖驗證題，18×12 格剛好放下牌子上的 216 個名字，名字扭曲成驗證碼、會慢慢波動；開場由（示意的）程式 0.9 秒交卷、評語打出來、答案顏色揭曉，再從 2024-03 重播名單怎麼長大；觀眾可以自己選格子交卷、按略過、拖時間尺、勾「我不是機器人」，右下角藏一份 humans.txt。電子書：同一張考卷發回來的樣子，16 階灰，「不清楚」的格子罩抖動灰霧，決定性

- 真實資料：ai.robots.txt 的 robots.txt 全部 221 個版本（名字的加入日、21 個撤下）與 robots.json 216 筆的會不會遵守、類別、來訪頻率；Searles 等 2023 表 3 的人與程式秒數、準確率；GitHub 上 robots.txt 約 1,095,680 份對 humans.txt 約 22,272 份
- 模擬：開場「程式 0.9 秒選了 55 個」是示意（隨機選三成格子）；名字只畫前五個字母並扭曲；其餘沒有模擬
- 授權：ai.robots.txt MIT；CAPTCHA 論文沒寫授權，只引數字，研究的受試者資料完全沒用；humanstxt.org 只引標語
- 取得：ai.robots.txt 2026-12-23（commit d63d4aa）；GitHub 搜尋 2026-12-23
- 說明了：牌子上每天有幾個名字、規則幾行、名單怎麼註記每個名字、每年新名字裡不清楚的比例
- 沒說明：爬蟲實際守不守規矩（註記是維護者寫的，不是實測）；全網有多少爬蟲；人與程式不是同一場考試（程式的數字來自論文引用的文獻）

## Sources · 來源

- ai.robots.txt — MIT  
  https://github.com/ai-robots-txt/ai.robots.txt
- Searles et al. 2023, An Empirical Study & Evaluation of Modern CAPTCHAs — figures quoted only  
  https://arxiv.org/abs/2307.12108
- humanstxt.org — CC BY-NC-SA 3.0, slogan quoted only  
  https://humanstxt.org/

Each dataset keeps its own licence and is not covered by this site’s “all rights reserved”.  
各資料保留自己的授權，不在本站「保留所有權利」的範圍內。
