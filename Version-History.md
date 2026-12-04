# Version History

## v13（2026-05）
- v13.2B：Nutrition、Board view、JSON import/export
- v13.3–13.9：GCS-T、drainages、ABG↔電解質連動、snapshot CRUD

## v14（2026-05 – 06）
| 版本 | 內容 |
|---|---|
| 14.0 | 升壓劑 preset + snapshot（rate → dose 計算、閾值分區、跨日 timeline） |
| 14.1 | 全域 preset 庫 `vsPresets`、抗心律不整類、neuro infusions |
| 14.2 | Daily Events（24h / 8h）與 carry-forward |
| 14.3 | 多頁列印（Today / Weekly / Stay）|
| 14.4 | Resp support type + MV mode |
| 14.5.x | CI 監測、TXT export、drainage snapshot |
| 14.6–14.9 | Trends：Infection 發燒曲線 · Hemo · Renal（KDIGO）· Resp（P/F、support band） |
| 14.11 | SOFA-2 |
| 14.12 | 專科 catalog + 每日 checklist、NC |
| 14.13.1 | Icon font 內嵌，完全離線 |
| 14.14 | 血糖 + insulin（IV / SC / sliding） |
| 14.15 | PN preset + 熱量合計 |
| 14.16 | 排便（Bristol、計入 output）、ScvO₂ / VO₂ / CRT |
| 14.17–14.18 | 輸血紀錄、Hematology trend、MTP → fluid balance |

## v15（2026-06 –）
| 版本 | 內容 |
|---|---|
| 15.0 | 本地去識別化 PouchDB store |
| 15.1 | 即時雙向 CouchDB 同步 |
| 15.2.x | 出院 disposition、ICU LOS、MRN 重複遮罩修正 |
| 15.3.0 | 衝突安全合併（union-by-id + LWW） |
| 15.3.1 | 刪除安全三鎖 |
| 15.3.2 | 不再自動種 demo、同步拒絕 demo 資料 |
| 15.3.3 | 行動裝置 reconcile |
| 15.3.4 | 同步 chip 永遠可見（PWA 可輸入密碼） |
| 15.4.0–15.4.2 | EN 配方 preset、bolus、PO 獨立 route |
| 15.4.3 | 床號自然排序 |
| 15.4.4 | Drainage carry-forward 修正 |
| 15.4.5 | 跨器官統一 Plan 檢視 |
| 15.4.6 | 可編輯 timeline 日期 |
| 15.4.7 | 升壓/鎮靜藥 active / inactive，VIS 排除停用 |
| 15.4.8 | Self prepared feeding 計入 intake |
| 15.4.9 | 24h I/O flag，修正累積重複計算 |
| 15.5.0 | 抗生素名稱 preset + Did you mean |
| 15.6.0 | Per-organ 用藥 |
| 15.6.1–15.6.2 | CPOT |
| 15.6.3 | MCS 設定 snapshot |
| 15.6.4 | 日期編輯 |
| 15.7.0 | 抗生素會診 |
| 15.7.1 | ABG 分析 |
| 15.7.2 | 報表修正 |
| 15.8.1 | Oxygen consult |
| 15.9.0 | Pinsky physiology |
| 15.9.2 | Sheet 修正、conflict-safe sync |
| 15.15.0 | Hemodynamics 加 VNERi（DAP / NE bitartrate × HR，閾值 2.6，可切換 base / bitartrate）（#18） |
| 15.14.0 | RRT 加 PD、med route 加 PR 塞劑、Event last 8 h ↔ 隔天 last 24 h 跨日同步、大便量加 shift（#16） |
| 15.13.0 | JSON 匯入時重對 preset id（保留泡法 / 劑量）、Resp 設定延續到下一天、引流 / UF 的 shift entry 不進 24h I/O（#14） |
| 15.12.0 | PharmD review：工具列 PharmD（警示數徽章）、app 內腎/肝/血毒性與交互作用篩檢、consult block 給 icu-pharmd skill；新增身高、AST/ALT/Alb、QTc、CRRT effluent（#12） |
| 15.11.1 | SOAP 匯出：S、O、A、P 四段分開；P 依 A 的問題編號對應列出 plan（#10） |
| 15.11.0 | Sheet 文字匯出新增「SOAP (EMR)」分頁：S = events、O = 器官系統、A/P = 依問題（由記錄資料與未完成 plan 產生，不推論診斷）（#9） |
| 15.10.1 | GCS-T 修正（V 不計分，E1 VT M1 = 2T）；勾選框改為 Intubated / Tracheostomy |
| 15.10.0 | Whole blood（計入 MTP）、Fibrinogen、ABG FiO₂ 改由 Resp 連動；第一個走 GitHub Flow 的版本 |

> v15.6.4 之後只有 commit 標題，細節待補。從現在起由 PR 描述自動留下紀錄。
