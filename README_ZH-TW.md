<div align="center">

<img src="icons/icon128.png" alt="OpenInfinity" width="96" />

# OpenInfinity

[简体中文](README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

</div>

OpenInfinity 是一款 Chrome 新分頁擴充功能，讓習慣 Infinity New Tab Pro 的使用者也能沿用熟悉的工作方式。將常用網站拖曳到資料夾、自訂搜尋引擎，或直接在新分頁記下待辦事項和 Markdown 筆記。

## 從原始碼安裝

先安裝 `Node.js` 和 npm。

```bash
git clone https://github.com/Boulea7/OpenInfinity.git
cd OpenInfinity
npm ci
npm run build
```

1. 開啟 `chrome://extensions`，啟用**開發人員模式**，按一下**載入未封裝項目**，選取建置後產生的 `dist/` 資料夾。
2. 開啟新分頁，按一下 ∞ 開啟面板。介面預設為簡體中文，可在 **设置 → 通用设置 → 语言** 切換為英文。
3. 開啟一般的 HTTP 或 HTTPS 網頁，按一下工具列上的 OpenInfinity，依提示授予讀取分頁的權限。確認標題，選擇文字、網站圖示或本機圖片。新增後另開分頁，確認點選圖示能回到原網頁。

也可以試用 `Ctrl+Shift+A`（macOS 為 `Command+Shift+A`）。若快捷鍵衝突，請到 `chrome://extensions/shortcuts` 查看實際設定。

<details>
<summary>版面配置示意</summary>

```text
┌────────────────────────────────────────────────────────┐
│                      ∞     搜尋 …                      │
│                                                        │
│  [GitHub]    [Gmail]    [YouTube]    [Notion]    [+]   │
│                                                        │
│        待辦    筆記    書籤    瀏覽紀錄    設定        │
└────────────────────────────────────────────────────────┘
```

</details>

## 自訂新分頁

| 用途 | 操作 |
| --- | --- |
| 整理網站 | 從預設清單新增網站，拖曳圖示排序，調整每列圖示數量和間距。 |
| 搜尋與查閱 | 切換 Google、百度、Bing 或 DuckDuckGo，視需要開啟書籤與瀏覽記錄。 |
| 變更外觀 | 選擇深色或淺色主題、時鐘樣式和本機桌布。線上圖庫包括 Unsplash、Pexels 和 Wallhaven。 |
| 查看天氣 | 可選用 Open-Meteo、和風天氣或 OpenWeatherMap。 |

## 資料與權限

[Manifest V3 設定檔](manifest.json)要求 `storage` 和 `alarms`。分頁、書籤、瀏覽記錄、擴充功能管理和清單中的網站存取權限皆為選用。搜尋字詞會傳給選定的搜尋引擎，線上桌布、網站圖示和天氣功能也可能向第三方發出請求。部分服務需參照 [.env.example](.env.example) 設定。打包到用戶端的 `VITE_*` 值可被讀取，請勿填入私密金鑰或散布含機密設定的套件。

圖示、筆記和設定等資料分別存放於 IndexedDB、localStorage 與 Chrome 擴充功能儲存空間。雲端同步仍在開發中。切換 Chrome 設定檔前，請到 **设置 → 备份** 匯出 JSON 並妥善保管。**匯入會覆寫現有資料**，請先另存一份備份。

## 參與專案

開發與驗證步驟請見[貢獻指南](CONTRIBUTING.md)。歡迎[回報問題](https://github.com/Boulea7/OpenInfinity/issues)、[提出建議](https://github.com/Boulea7/OpenInfinity/issues/new)或[為專案加星](https://github.com/Boulea7/OpenInfinity/stargazers)。

程式碼採用 [MIT 授權條款](LICENSE)。文件採用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。
