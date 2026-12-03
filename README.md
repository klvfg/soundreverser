# ECHOFLIP Voice Reverser PWA

這是 ECHOFLIP 錄音、正放、倒放與 WAV 匯出的手機版 PWA。錄音與音訊處理都在裝置本機完成。

## 檔案

- `index.html`：PWA 入口，保留原本所有錄音功能
- `manifest.webmanifest`：手機安裝資訊
- `sw.js`：離線快取與重新載入支援
- `icon.svg`：應用程式圖示
- `voice_recorder_reverser.html`：未修改的原始檔案

## 手機安裝

1. 將整個資料夾部署到 HTTPS 網站，例如 GitHub Pages、Netlify 或其他靜態主機。
2. Android Chrome 開啟網站後，選單選擇「安裝應用程式」或「加到主畫面」。
3. iPhone Safari 開啟網站後，按分享，選擇「加入主畫面」。
4. 首次錄音時允許麥克風權限。

錄音最多 10 秒；可以播放原音、倒放音效，並以 16-bit PCM WAV 分享或下載。未經使用者確認，不會自動上傳錄音內容。
