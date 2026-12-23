# Mochi & Merge

2048 數字合成 × 美少女陪伴養成的療癒小遊戲（PWA）。

- 純靜態網站，不需要建置步驟，直接部署整個資料夾即可。
- 進度存在瀏覽器的 localStorage，沒有註冊登入；設定裡可以匯出／匯入存檔。
- 更新遊戲內容後，記得把 `sw.js` 裡的 `VERSION` 加 1，玩家才會拿到新版。

## 檔案結構

- `index.html`：整個遊戲（React 18 + htm，不需編譯）
- `assets/`：角色、道具、房間圖片
- `icons/`、`manifest.webmanifest`、`sw.js`：PWA 設定與離線快取
- `vendor/`：React、ReactDOM、htm 程式庫
