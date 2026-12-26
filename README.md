# 人工智能 (AI) 奪寶奇兵機械人挑戰賽 (陸) 2027 — 參賽學生網上自學課程

## 檔案結構

- `index.html`：完整單頁課程（HTML5、Tailwind CSS CDN、Vanilla JavaScript）。
- `assets/`：課程標誌、封面及主題圖片。
- `audio/`：24 段粵語旁白 MP3（20 段內容旁白 + 4 段觀看影片指示）。
- `.nojekyll`：避免 GitHub Pages 使用 Jekyll 處理靜態檔案。

## GitHub Pages 發佈

1. 在 GitHub 建立新的 Repository。
2. 將本資料夾內全部檔案上載到 Repository 根目錄（`index.html` 必須在根目錄）。
3. 到 Repository 的 **Settings → Pages**。
4. **Source** 選擇 **Deploy from a branch**，Branch 選 **main**，資料夾選 **/(root)**，然後儲存。
5. 等候 GitHub Pages 發佈完成後，以提供的網址開啟課程。

## 影片連結

四段影片均已改為 SharePoint 外部連結，不包含在本資料夾內，因此不需要上載大型 MP4 檔案。如 SharePoint 影片網址有變，只需在 `index.html` 搜尋 `video-external-link`，修改對應的 `href`。請確保四段影片的 SharePoint 分享權限允許目標學生開啟。

## 學習記錄

學習進度、勾選清單及小測驗最佳成績只儲存在使用者瀏覽器的 `localStorage`，不需要伺服器或資料庫。
