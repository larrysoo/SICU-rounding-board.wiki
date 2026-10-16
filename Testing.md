# Testing

## 現況
- CI：`scripts/check.mjs`（inline script 語法、版號一致、身分證格式）每個 PR 自動跑
- 過去的 headless 測試（共 ~300 項）寫在各 session 的暫存目錄，**大多未進版控**：
  - de-id 53 · PouchDB mirror 36 · sync 30 · discharge 27 · merge 12 · 3-way conflict 6
  - v14.x：calc engine、events、transfusion、glycemic、PN、bowel/hemo
  - v15.4.x：nutrition、`bedCmp`、`reconcileDrains`、plan 聚合、`oEditDay`、24h I/O、`spVol`
- jsdom 全開機 smoke test 已放棄（jsdom 與 PouchDB / IndexedDB 不合），實機測試取代。

## 待補（建議依序）
1. 測試 harness：從 `index.html` 抽出純函式（`mergePatientDocs`、`iculosCalc`、`snap24h`、`feedSplit`、`bedCmp`…）在 Node 執行
2. 優先補「改壞會傷資料」的部分：merge、刪除三鎖、fluid balance 四處一致
3. 臨床計算：SOFA-2、VIS、KDIGO、CPOT、EN/PN kcal
