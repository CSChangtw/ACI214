# CsQC — ACI 214 混凝土品質管制圖 v2.01

[![PWA Ready](https://img.shields.io/badge/PWA-Ready-blue)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)

> **ACI 214 Concrete Compressive Strength Quality Control Chart**

## 線上使用 / Live Demo

部署後可透過 GitHub Pages 直接使用：  
`https://<your-username>.github.io/<repo-name>/`

## 功能 Features

- ACI 214 品質管制圖（X̄、R、移動全距等管制線）
- 異常判定（Nelson / Western Electric 法則）
- 統計卡片摘要（平均、標準差、Cv、V/S 比等）
- PDF 報告匯出（jsPDF）
- **PWA 支援**：可安裝至手機桌面，離線使用

## 部署至 GitHub Pages

1. Fork 或上傳本資料夾至 GitHub Repository
2. 進入 **Settings → Pages**
3. Source 選 `main` branch，資料夾選 `/ (root)`
4. 儲存後等待約 1 分鐘，即可透過 HTTPS 連結存取

> PWA 需要 HTTPS，GitHub Pages 預設提供，無需額外設定。

## 安裝至手機 Install as App

- **Android (Chrome)**：網址列右側點選「安裝應用程式」
- **iOS (Safari)**：點選分享按鈕 → 「加入主畫面」

## 檔案結構

```
CsQC_PWA/
├── index.html          # 主程式
├── manifest.json       # PWA Manifest
├── sw.js               # Service Worker（離線快取）
├── apple-touch-icon.png
├── favicon-32.png
├── icon-72.png … icon-512.png
└── README.md
```

## 版本 Version

- v2.01 — 初始 PWA 發布版本

## 授權 License

© CsQC. All rights reserved.
