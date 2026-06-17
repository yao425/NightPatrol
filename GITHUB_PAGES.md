# GitHub Pages 部署

這個資料夾就是 Google Play 與 AdMob 要讀取的公開網站根目錄。

需要公開的網址：

- 首頁：`https://<你的 GitHub 帳號>.github.io/<repo 名稱>/`
- 隱私權政策：`https://<你的 GitHub 帳號>.github.io/<repo 名稱>/privacy-policy/`
- app-ads.txt：`https://<你的 GitHub 帳號>.github.io/<repo 名稱>/app-ads.txt`

啟用方式：

1. 將專案推到 GitHub。
2. 到 GitHub repo 的 `Settings` > `Pages`。
3. `Build and deployment` 選 `Deploy from a branch`。
4. Branch 選主要分支，資料夾選 `/docs`。
5. 等 GitHub Pages 發布完成，再把公開網址填到 Google Play 與 AdMob。

AdMob 驗證內容目前是：

```txt
google.com, pub-4375486684704480, DIRECT, f08c47fec0942fa0
```
