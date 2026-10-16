# Dev Guide

## 與 Larry 合作
- 用**繁體中文**溝通，臨床與技術名詞保留英文
- Mobile-first：MacBook Safari + iPad PWA
- **一次一小步；先確認設計再寫程式**
- 他會仔細 review：要驗證，不要含糊。明確區分「headless 已驗證」與「需實機測試」

## 改 index.html
- 檔案很大：先 `grep -n` 找位置，局部修改，不要整檔重寫
- 改完跑 `node scripts/check.mjs`
- 每次發版 bump：畫面版號 `vX.Y.Z ·` + `sw.js` 的 `CACHE`

## 踩過的坑
- **整個 app 是一個 IIFE**：在 console 裡 `typeof syncStart` 永遠是 `undefined`，不代表壞掉。要用行為驗證（PouchDB `allDocs` 筆數、`pdbBoot` log）。
- **Safari Web Inspector 會在 reload 後把 console 綁到 `sw.js`**（找不到 `document`）。先 `console.log(location.href)` 確認 context。
- **PWA 和 Safari 分頁儲存分開**；PWA 無法用 Inspector 連 console。
- **PouchDB 拒絕 `_` 開頭的自訂欄位**（整批寫入會失敗）。
- 全域 `input{}` 樣式會撞到原生 radio → 用樣式化按鈕 + hidden value。
- `oM(h, cb, wd)` 的 HTML 必須同時有 `[data-cn]` 和 `[data-ok]`，否則開啟時 throw。
- 新增需要排除在「內容變更」之外的 meta 欄位，要加進 `_stableStr` 的排除清單。
- Active/inactive 清單渲染要**保留原始陣列 index**（`_card(v,i)` 模式），否則編輯會改錯項目。
- 管子/藥物要用 ⏹ Stop，不要 ✕ 刪除；刪除後前一天仍 active 的會再被 carry 過來。
- 遠端資料「看起來是空的」時，先用有權限的帳號確認，**絕不在單次低權限讀取後做破壞性操作**。

## 個資紅線
- Repo、issue、wiki 全部公開：只能用合成 demo 資料
- Free-text 欄位會原樣同步，app 內也不應輸入個資
