# 8th-wall-aframe-face-detection

這是一個使用 8th Wall / A-Frame 的臉部追蹤 WebAR 範例專案。

## 環境需求

- Node.js 18 以上
- npm

## 安裝

```bash
npm install
```

如果專案已經有 `node_modules`，可略過這一步。

## 本機開發

啟動開發伺服器：

```bash
npm run serve
```

預設會由 `webpack-dev-server` 啟動本機站台，常見網址為：

```text
http://localhost:8080
```

## 建置正式版本

```bash
npm run build
```

建置完成後，輸出檔案會在 `dist/`。

## 專案結構

- `src/index.html`：8th Wall / A-Frame 場景與 face tracking 設定
- `src/app.js`：前端程式入口
- `src/assets/`：模型與貼圖資源
- `config/webpack.config.js`：webpack 設定
- `external/`：8th Wall 相關外部資源

## 目前場景內容

這個範例目前會：

- 啟用前鏡頭臉部追蹤
- 載入 `head-occluder.glb`
- 顯示 face mesh
- 在額頭位置附加一顆球體
- 啟用拍照/錄影按鈕

## 修改建議

如果要調整效果，通常從這些檔案開始：

- 修改場景物件、face anchor、燈光：`src/index.html`
- 加入互動邏輯：`src/app.js`
- 替換模型或圖片：`src/assets/`

## 注意事項

- 這類 WebAR 功能通常需要使用手機瀏覽器測試。
- 如果要讓手機連線到開發站台，通常需要同網段，或另外使用 HTTPS tunnel，例如 ngrok。
- `config/webpack.config.js` 已允許 `.ngrok-free.dev` 網域作為開發主機。
