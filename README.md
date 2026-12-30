# MÍRO 微旅香氛網站

GitHub Pages 靜態網站，使用 `index.html` 和 `assets/`，無需建置工具。

## 啟用 GitHub Pages

1. 開啟 repository **Settings → Pages**。
2. 在 **Build and deployment → Source** 選擇 **GitHub Actions**。
3. 推送到 `main` 後，`.github/workflows/pages.yml` 會自動發布網站；也可到 Actions 手動執行 workflow。
4. 部署成功後，網站網址會顯示在 repository 的 **Settings → Pages** 或 workflow 部署摘要。

`AI-PROMPT-LOG.md` 記錄網站需求演進。「加入購物車」目前提供前端商品數量與加入提示，尚未連接付款或後端購物系統。
