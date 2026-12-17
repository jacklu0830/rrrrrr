# 循環地城：綠色生存者

- `index.html`：官方網站首頁（選擇玩法、介紹影片）
- `game/`：地城遊戲
- `recycle/`：循環杯回收掃描器（手機鏡頭）
- `structure/`：結構視覺分析器（手機鏡頭）
- `assets/intro.mp4`：介紹影片

## 注意
兩個鏡頭工具在 GitHub Pages 上預設顯示「示範資料」。要啟用真實 AI 分析，請把 Vision API 放在自己的後端（金鑰不可寫在前端），再把後端網址填入 `recycle/index.html` 與 `structure/index.html` 中的 `API_ENDPOINT`。
相機功能需要 HTTPS，GitHub Pages 預設為 HTTPS。
