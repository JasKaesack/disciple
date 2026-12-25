# 宿宿大師表單（LIFF）

宿宿大師的表單網頁，在 LINE 裡打開，讓你不用打字就能操作：

- 記一筆／換匯／還錢
- 旅程設定
- 旅伴
- 我的帳
- 分頭行動

這個資料夾放上 GitHub Pages 後的設定：

1. 編輯 `config.js`，填兩個值：
   - `liffId`：LIFF ID
   - `api`：Apps Script 部署網址（…/exec）
2. LINE Login 頻道 → LIFF 的 Endpoint URL 填這個 GitHub Pages 網址（Size：Full、Scopes：openid）。
3. Apps Script 的指令碼屬性填 `LIFF_ID`、`LOGIN_CHANNEL_ID`、`LIFF_PAGE`（這個網址），執行「建立圖文選單」。

`richmenu-trip.png`、`richmenu-money.png`、`richmenu-set.png` 是私訊下方三頁圖文選單的圖。檔名不要改，「建立圖文選單」會從這裡抓。

完整步驟看「安裝步驟_圖文選單與表單.md」。

網頁裡沒有密碼，也沒有帳本資料。每次送出前，都會先跟 LINE 驗證是誰在用；只有說過「我是＿＿」報到的人能用。
