# SafeRoute NT

這是一個可直接部署到 GitHub Pages 的靜態網頁專案。

## 線上瀏覽

部署完成後，公開網址會是：

```text
https://mi094870.github.io/123/
```

## 本機預覽

在專案根目錄執行：

```powershell
python -m http.server 8000
```

然後開啟：

```text
http://localhost:8000
```

## 主要檔案

- `index.html`：頁面結構
- `styles.css`：畫面樣式與響應式排版
- `app.js`：展示資料、互動邏輯與 SVG 地圖渲染
- `.github/workflows/pages.yml`：GitHub Pages 自動部署設定

## 備註

目前資料為展示用範例，不是即時真實交通資料。
