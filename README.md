# 日文 N1 學習系統
https://materhorn.github.io/japanese-n1-study/

給中文使用者的日文自學系統，從五十音、N5–N4 課程、N3 與 N2 銜接，一路到 N1，單字、文法、片語、填空、讀解、聽解每一級都有。整個系統就是一個檔案：`index.html`（`sw.js`、`manifest.webmanifest` 和圖示只是讓網址版能加到手機主畫面、沒網路也能開）。

## 使用

- 平常請開雲端版：<https://claude.ai/artifact/CTvLQfR48ybG2V54A1huLQ>（要登入 Claude 帳號，手機和電腦的進度會同步）
- 網址版不用登入，也可以加到手機主畫面，沒網路也能開。進度只存在那個瀏覽器，不會跟雲端版同步。

## 注意

- 學習進度不在這個存放庫裡。要備份，請到系統的「進度」頁按「下載備份」。
- 修改 `index.html` 之後，雲端版不會自動更新，要另外請 Claude 更新。
- 教材與題目是自編的練習題，不是歷屆試題。
- 目前內容：
  - 單字 4,292 個：N5 到 N4 1,572 個、N3 1,380 個、N2 768 個、N1 572 個（含慣用語和諺語）
  - 文法 412 條：基礎 74、N3 98、N2 105、N1 135，每條都有考題
  - 讀解 40 篇、聽解 34 段（另有 36 課的課程對話）、即時応答 70 題，填空和其他題型分五級，N5 到 N1 都有模擬測驗
- 還不夠的地方：拿坊間整理的單字表比對，N5、N4 收了九成多，N3 約七成，N2 約四成多，N1 約兩成（官方沒有公布單字表，只能當參考）。考 N2、N1 之前，要再補單字，並搭配歷屆試題或市售模擬題。
- 「什麼時候考得到」用公開的學習時數估算，只能抓方向。

## 授權與資料來源

挑選單字時，參考了 [open-anki-jlpt-decks](https://github.com/jamsinclair/open-anki-jlpt-decks)（源自 [tanos.co.uk](http://www.tanos.co.uk/jlpt/) 的 JLPT 單字表），只用來看還缺哪些字；中文解釋和例句都是自編的。

五十音筆順圖的資料來自 [KanjiVG](https://kanjivg.tagaini.net)（© Ulrich Apel，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)），座標經過精簡。`index.html` 裡的 `STROKE` 資料依同一授權釋出。
