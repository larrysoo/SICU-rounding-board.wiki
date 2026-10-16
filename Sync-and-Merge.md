# Sync and Merge

## 同步
- `PDB.sync(REMOTE, {live:true, retry:true})`，本地 `sicu_local` ↔ 遠端 CouchDB（僅私人網路可達）。
- 密碼只存在各裝置本機，由 `syncAuthFetch` 以 Basic auth header 注入；**絕不寫死、不 commit、不進 URL**。
- App bar 的同步 chip：○ off · ◐ connecting · ◑ syncing · ● synced · ◌ offline · ● error；點擊開關或重新輸入密碼。
- **PWA 與 Safari 分頁的儲存是分開的**，每個 PWA 安裝都要在 app 內輸入一次密碼。

## 衝突合併（v15.3，`mergePatientDocs`）
每次 pull 後自動執行 `syncResolveAll()`：
- 有 `id` 的陣列（snapshots、plan、events、vasoactives、drainages…）→ **union by id**，兩台裝置新增的項目都保留
- 其他陣列 → 依值 union（stable-stringify 去重）
- 物件 → 逐 key 遞迴合併
- 純量衝突 → **last-write-wins by `mtime`**；平手時以 rev 高度、再以 rev id 決定（各裝置算出相同結果）
- **刪除不傳播**（保守：寧可多留，不默默消失）
- 已知取捨：`mtime` 是整份病人文件層級，兩台離線裝置同時改同一病人的**不同頂層純量**，後存者全贏。臨床陣列資料不受影響。未來可升級為 3-way merge。

## 刪除安全鎖（v15.3.1，改 flush/delete 路徑時三鎖都要保留）
1. `S.patients` 為空時 `pdbFlush` 直接返回，什麼都不寫、不刪
2. 刪除**只能明確指定**（`pdbMarkDeleted` → `PDB_DELETED`），絕不從「S 裡沒有」推論為刪除
3. 本地病人數 < store 的 50% 且差距 ≥ 3 時，該輪跳過所有刪除

## Demo 防污染（v15.3.2）
- 空的 localStorage **不再自動種 demo 病人**；demo 改為手動載入，且設定過同步後停用
- `syncStart` 在偵測到 demo 資料時拒絕啟動；`pdbFlush` 跳過 demo 病人

## Reconcile（v15.3.3）
行動裝置初次 pull 的 `change` 事件不可靠 → `syncReconcile()` 在 sync `paused` 時把 PouchDB 有、清單沒有的病人補進 `S`。**只增不刪、不覆寫**。

## 全域 preset 同步：8 個接點必須同步修改
`S` init · `ld()` · boot seed · `expJSON` · `impJSON` import-merge · `meta:globals` 寫入（`pdbFlush`）· `syncOnPull` 套用 · `syncReconcile` 套用
（漏了後兩個，跨裝置同步會無聲壞掉）
