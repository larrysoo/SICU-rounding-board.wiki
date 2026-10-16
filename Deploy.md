# Deploy

## 流程
1. issue → `feat/<#>-name` branch → commit
2. bump 版號（畫面 `vX.Y.Z ·` + `sw.js` `CACHE`）
3. push → 開 PR（`Closes #<#>`）→ CI 綠勾 → merge
4. GitHub Pages 約 1 分鐘後更新：https://larrysoo.github.io/SICU-rounding-board/
5. 穩定版打 tag：`git tag vX.Y.Z && git push origin vX.Y.Z`

通常只改 `index.html` + `sw.js`；`manifest.json`、icons、`pouchdb.min.js` 很少變。

## 讓裝置拿到新版
- **MacBook Safari**：Develop → Empty Caches → ⌘R
- **iPad / iPhone PWA**：完全關閉再開
- 卡在舊版：Service Worker 被舊 cache 鎖住 → 清除網站資料，或網址加 `?v=新版號` 重開
- **要開同步的裝置，清單若出現 ICU-1/2/3 demo 病人，先 Import 乾淨資料再開同步**

## 每次查房後
Export JSON 備份（最便宜、最可靠的復原手段）
