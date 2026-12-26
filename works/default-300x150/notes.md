# Default, 300 × 150 · 預設值

2026 · © xxeye · https://xxeye.github.io/rights/

In the middle is a default canvas with nothing drawn on it: 300 × 150. Around it is its title: the full text of one prompt a month from a public prompt list, growing from 74 words (2022-12) to 181 (2026-11) while the list grew from 10,521 to 1,671,792 words. Canvas commands in the title are run literally: 1,529 scales, fills and translates, 0 pixels changed. The HTML spec grew ninefold; the sentence “defaults to 300 … to 150” has not moved in twenty years. Follow the title and you get this picture.

Web: a real canvas without width or height, surrounded by its title. E-ink: the same with a 6× magnifier.

To use: Drag the slider to change the month; hover a ring to read it; write a prompt and press Generate; it is kept in your browser only.

## In the picture

The thing in the middle is a real <canvas> with no width or height, so the HTML specification gives it 300 × 150, and nothing is drawn on it. Around it is its title: a public list of prompts, one prompt for each month in which the list changed (length within one word of the median, most picture words), set in full, one ring a month, nothing cut. The outer ring is 2022-12, the inner one 2026-11. Read clockwise from the top left corner.

Follow the title and you get this picture. When the title contains a canvas command (fill, scale, translate …) it is run literally, with no arguments. The 34 rings contain 1: one TypeError, none silent. The whole list of 2026-11 contains 1,529: 714 errors, 815 silent. Pixels changed: 0.

Prompt list: 3,259 prompts, 1,671,792 words in 2026-11; 136 prompts, 10,521 words in 2022-12; median length 73 → 181 words. 34 rings, 8 different titles; letters 10.3 px high outside, 1.25 px inside.

Source of the HTML specification: the sentence “defaults to 300 … to 150” is there in all 22 samples since 2006, word for word (markup and line breaks aside). In the small chart: thick, words in the list; thin, bytes in the specification; dashed, pixels in the canvas (log scale).

The negative prompt is longer: “worst quality, low quality” in 44,160 files, “masterpiece, best quality” in 39,616 (GitHub code search estimates).

## Data label

- Real data: 34 monthly versions of prompts.csv: number of prompts, words, median length, full titles, canvas command words; 22 samples of the HTML specification’s source: bytes, lines, whether the sentence is there; GitHub code search: “worst quality, low quality” 44,160 files, “masterpiece, best quality” 39,616 (estimates); TypeErrors and pixels measured in the browser
- Simulated: nothing simulated. The rule for choosing titles is ours (within one word of the median, most picture words), so it leans towards image prompts; where the reading light starts is random
- Licence: prompts.csv CC0 1.0; WHATWG HTML Standard CC BY 4.0
- Retrieved: prompts.csv, the HTML source and search counts, 2026-12-24
- Shows: the list grew more than a hundredfold in four years and the median prompt by half as much again; the specification grew ninefold while the sentence stayed the same; canvas commands run literally change no pixel
- Doesn’t show: that longer prompts are useless (an interpreter with no arguments is a joke); that this list is how everyone writes prompts; whether the sentence changed between yearly samples

## 中文

中間是一塊什麼都沒畫的預設畫布，300 × 150。四周是它的標題：一份公開提示詞清單每個月挑一則的全文，從 2022-12 的 74 字長到 2026-11 的 181 字，清單本身從 10,521 字長到 1,671,792 字。標題裡的畫布指令照字面執行：1,529 個 scale、fill、translate，改變的像素 0。HTML 規格長了九倍，「defaults to 300 … to 150」那一句二十年沒動。照標題做，會得到這張。

網頁：深色牆上一塊真的、沒寫寬高的 <canvas>（所以是規格給的 300 × 150，一直透明）；四周一圈一圈排滿它的標題：提示詞清單 34 個月份各一則的全文，越往裡字越小；光點沿著圈讀標題，讀到 fill、scale、translate 這些畫布指令就真的照字面執行、記一行，改變的像素即時讀出來；每 11 秒全部退掉、從 2022-12 一圈一圈重排；放大鏡沿內圈繞（重新排字），停在一圈看那個月份；拖時間軸；自己寫提示詞按「生成」（只記在你的瀏覽器）。電子書：白紙，300 × 150 的細框在正中、框裡全白，墨全部來自標題；6 倍放大鏡；右欄是清單、規格、畫布三個數字、對數小圖與一個大大的 0

- 真實資料：prompts.csv 34 個月份版本的則數、字數、中位字數、標題全文、畫布指令字數；HTML 規格原始檔 22 個樣本的 bytes、行數、那一句在不在；GitHub 程式碼搜尋 "worst quality, low quality" 44,160、"masterpiece, best quality" 39,616 檔（估計）；直譯器的 TypeError 與像素數是在瀏覽器裡實測
- 模擬：沒有模擬。標題的挑法是我定的規則（中位數 ±1 字內、圖像字最多），所以偏向做圖的提示詞；網頁的閱讀光點位置是亂數
- 授權：prompts.csv CC0 1.0；WHATWG HTML Standard CC BY 4.0
- 取得：prompts.csv、HTML 規格原始檔與搜尋計數，2026-12-24
- 說明了：清單四年長了一百多倍、中位提示詞長了一倍半；規格長了九倍、那一句文字沒改；照字面執行的畫布指令不改變任何像素
- 沒說明：提示詞越長越沒用（零參數的直譯器是玩笑）；清單代表大家怎麼寫提示詞；年份樣本之間有沒有改過那一句

## Sources · 來源

- prompts.csv, f/awesome-chatgpt-prompts — CC0 1.0  
  https://github.com/f/awesome-chatgpt-prompts
- WHATWG HTML Standard — CC BY 4.0  
  https://github.com/whatwg/html
- GitHub code search — counts only  
  https://github.com/search

Each dataset keeps its own licence and is not covered by this site’s “all rights reserved”.  
各資料保留自己的授權，不在本站「保留所有權利」的範圍內。
