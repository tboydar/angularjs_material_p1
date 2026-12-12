# Angular Material 載入動畫

> **歷史範例**　這份 Angular 4 範例只供閱讀。舊版依賴有尚未修補的安全警示，請勿將附帶的建置檔部署到公開網站。

這個 2017 年的練習在 Angular 歡迎頁上方加入一個圓形載入動畫。雖然儲存庫名稱沿用了「angularjs」，實際專案使用 Angular 4 和 Angular Material 2 的測試版，詳見 [ngnew/package.json](ngnew/package.json)。

## 從畫面找到程式碼

1. [元件範本](ngnew/src/app/app.component.html) 把 `<md-spinner>` 放在標題前。頁面沒有等待資料載入的邏輯，動畫會持續顯示。
2. [根模組](ngnew/src/app/app.module.ts) 匯入 `MatProgressSpinnerModule` 與 `BrowserAnimationsModule`。
3. [建置輸出](ngnew/dist/) 保留當時的 HTML、JavaScript 與 [第三方授權聲明](ngnew/dist/3rdpartylicenses.txt)。

如要重現當年的環境，請在隔離的工作目錄中操作。[Angular CLI 使用說明](ngnew/README.md) 裡的指令都以 `ngnew/` 為起點。
