# Roadmap

（逐項轉成 GitHub issue 後，本頁只保留方向）

## 工程
- 測試 harness 進版控（見 [[Testing]]）
- README 更新（仍停在 v13.2B，且寫「無網路連線」）
- 同步端點改為 app 內設定，不寫死在程式
- `syncReconcile` 擴大為也更新「已變更」的病人
- 全 3-way merge（消除整份文件 LWW 的取捨）
- 清除本地已出院舊資料、保留遠端
- 移除 `pouchdb.min.js` 的 sourceMappingURL（console 404）

## 功能
- App 內 QC 統計：死亡率、ICU LOS 分布、disposition
- 受信任裝置間加密傳遞 id-map（iPad 顯示真實姓名）
- PO 常用飲食 preset（選配）

## 研究
- Extract 工具補上 meds、MCS snapshots、CPOT
- 歷史 free-text 藥名 / 部位的對照表
