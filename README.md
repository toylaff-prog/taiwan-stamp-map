# 台灣無障礙集章地圖

到現場掃 QR code 蓋章的集章網站。有台中、台北、宜蘭、南投、台南的無障礙半日遊，還有**長流社區（南投縣國姓鄉）的 7 站集章冊**。

這是純網頁，不用安裝、不用後端，也不用登入。章存在遊客自己的瀏覽器裡。

## 網址

- 首頁：https://toylaff-prog.github.io/taiwan-stamp-map/
- 長流社區集章：https://toylaff-prog.github.io/taiwan-stamp-map/#changliu
- 長流社區立牌：https://toylaff-prog.github.io/taiwan-stamp-map/#changliu-signs

網站由 GitHub Pages 產生。改了 `main` 裡的檔案，過一兩分鐘網站就會更新。

QR code 裡的網址寫在 `index.html` 的 `PAGE_URL`。換網址時要一起改，而且**舊的立牌會掃不開，要重印**。

## 改內容

地點、電話、設施都在 `data.js`。每一項資料後面的數字是可信程度：

| 數字 | 意思 |
|---|---|
| 0 | 待確認 |
| 1 | 官方有寫 |
| 2 | 官方說法不一 |
| 3 | 其他網頁寫的 |

- `id` 有人蓋過章就不要改，不然他們的章會不見。
- `code` 印在立牌上，印好後不要改。
- 長流社區地圖上的貼紙位置在 `index.html` 的 `SPOT`。

## 社區故事

長流社區每一站有一段 `story`（在 `data.js`）：`t` 標題、`p` 段落、`d` 日期和事情、`img` 和 `alt` 照片。沒有 `story` 的站不會顯示。`years` 是社區大事記。

- 內容整理自協會臉書粉專的貼文，還沒請社區確認。
- 照片放在 `img/`，只用沒有拍到臉的。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 網頁和程式 |
| `data.js` | 路線和地點資料 |
| `art.js` | 貼紙和動物圖案 |
| `img/` | 社區故事的照片 |
| `map.js` | 台灣地圖輪廓 |
| `qrcode.js`、`jsqr.js` | 產生和讀取 QR code |
| `LICENSES.txt` | 用到的開源套件授權 |

## 目前的限制

- 這是原型。設施資料大多整理自網路搜尋，還沒有現場查核；長流社區的內容也還沒請社區確認。
- 出門前請先打電話問。
- 換手機或清除瀏覽器資料，章就會不見。
