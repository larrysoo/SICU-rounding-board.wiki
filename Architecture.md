# Architecture

## 組成
- **單一 `index.html`**（~480 KB）：HTML + CSS + 一個大型 IIFE 的 vanilla JS，無 build step。
- `sw.js`：service worker，cache-first app shell；跨網域請求一律不攔截（同步流量不會被快取）。
- `pouchdb.min.js`：PouchDB 9.0.0（v15.0 加入，之後未變）。
- Tabler icon font 已 subset 並 base64 內嵌（v14.13.1 起完全離線）。

## 三層儲存（v15 stack）
記憶體中的 `S` 物件是 UI 渲染的唯一真實來源。

| Store | 內容 | 範圍 | 同步 |
|---|---|---|---|
| `localStorage[SK]`（`SK='larrys_sicu_rounds_v13_2b'`） | 完整的 `S`（病人 + presets + UI 狀態） | 單一裝置 | 否，開機來源與後備 |
| `localStorage['SICU_idmap']` | 病人真實身分對照 | 單一裝置 | **永不同步** |
| PouchDB `sicu_local` | 去識別化的 `patient:<id>` 與 `meta:globals` | 單一裝置 IndexedDB | 是 |
| 遠端 CouchDB | 去識別化文件 | 私人網路 | 是 |

- 遠端只收去識別化文件；顯示時由裝置上的 id-map **hydrate** 回真實身分。沒有 id-map 的裝置顯示空白姓名，這是設計如此。
- **Free-text 欄位不會被去識別化**，不可輸入個資。

## 開機流程
`ld()` 從 localStorage 載入 `S`（即時）→ `rM()` 渲染 → `pdbBoot()` 開 PouchDB、首次 migration、種 content hash → `syncBoot()` 啟動即時同步。
`sv()` 寫回 localStorage 並呼叫 `pdbOnSave()`（debounce 後去識別化 flush）。

## 程式地圖（函式名比行號可靠）
- 核心：`eP()` 病人形狀 · `ld()`/`sv()` 存取 · `mg(p)` migration · `cfd()` 跨日 carry-forward
- 畫面：`rM` 主畫面 · `rL` 病人清單 · `rH` 病人標頭 · `rBoard` 看板 · `rPS` 列印 · `rTrends` 趨勢圖
- 各器官：`rHemo` `rABG` `rRenal` `rNutr` `rNeuro` `rInf` `rTransfuse` `rBowel` `rGlu` `rSurg` `rPast`
- 共用區塊：`rSP`（Plan/Notes footer，ABG 沒有）· `rMeds`（per-organ 用藥）
- 內嵌模組（皆在 IIFE 內）：
  - **de-id**：`mrnMask` `deidPatient` `idmap*` `hydratePatient`
  - **pdb**：`pdbFlush` `pdbOnSave` `pdbBoot` `pdbMarkDeleted` `pdbReset`
  - **sync**：`syncStart/Stop` `syncAuthFetch` `syncOnPull` `syncReconcile` `syncResolveAll/Doc` `syncResetFromServer`
  - **merge**：`mergePatientDocs` `_mergeVal` `_stableStr` `_contentKey`（純函式，無 DOM 相依）
  - **dispo**：`DISPO_OPTS` `iculosCalc` `isActive` `dischargeApply` `reactivatePatient` `oDischarge`
- Modal 開啟函式以 `o` 開頭：`oPatient` `oFd` `oMC` `oMCSnap` `oAbx` `oEditDay`…；共用 modal 殼 `oM(html, cb, wd)`。
