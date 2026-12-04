# Data Model

## 頂層 `S`
`patients[]` · `currentId` · `currentDay` · 全域 preset 庫：`vsPresets`（升壓/鎮靜藥）、`pnPresets`、`enPresets`、`abxPresets` · `specs`（專科 catalog）

## 病人
`{ id, name, mrn, bed, admitDate, spec, pastHx(5類), cultures[], antibiotics[], surgeries[], bg_target_lo=140, bg_target_hi=180, dispo, dischargeDate, iculos, days:{ 'YYYY-MM-DD': day }, mtime }`
- `days` **只以日期字串為 key**，ICU day 編號依排序位置計算（所以 `oEditDay` 改 key 後會自動重排）。
- id 前綴 `pt_` = 真實病人；`p_` = demo。

## 每日 / 器官
`day[organ]`，organ ∈ hemo · resp · abg · renal · nutr · neuro · inf · heme …，每個器官常見欄位：
`snapshots[]`（有時間戳的量測）· `monitor`（由 snapshots 合併出的最新值，`syncMon`）· `plan[]` · `notes` · `meds[]`

重點結構：
- `hemo.vasoactives[]`、`neuro.infusions[]`：`{…, active}`，absent ⇒ active
- `hemo.mcs[]`：`{id,type,subtype,startDate,det,active,params,snapshots:[{id,time,params}]}`；`params` 是最新 snapshot 的鏡像（`mcSync`）
- `renal.snapshots[]`：含 `is24h`（absent ⇒ true）；`drainages[]`
- `renal.drainages[].snapshots[]`、`renal.uf.snapshots[]`：也含 `is24h`（v15.13，absent ⇒ true）
- `S.neSalt`：`base` / `bitartrate` / 未設定（= base）。存在 `meta:globals`，也在 JSON 匯出 / 匯入（v15.15，VNERi 用）
- `nutr.bowel.snapshots[]`：也含 `is24h`（v15.14，absent ⇒ true）
- `events.e24[]` / `events.e8[]`：可有 `link`（v15.14），D 的 e8 與 D+1 的 e24 共用同一個值
- `renal.dialysis`：`CRRT` / `HD` / `SLED` / `PD` / null
- med `route` 新增 `PR (suppository)`
- resp snapshot 可有 `carried:true`（`cfd` 延續的設定；編輯後移除）
- `nutr`：`nrs / rq / target_kcal / target_protein / feedings[] / gi / glucose / bowel / insulin / support / plan`
- feeding：`{id,route,formula,active,note,kcal,protein,rate,feed_mode,bolus_vol,bolus_freq,en_preset_id,pn_type,pn_preset_id,volume_ml}`
- `heme.transfusions[]`：`{id,time,product:'PRBC'|'Plt'|'FFP'|'Cryo'|'WBC'|'WB',units,note}`
- `heme.monitor.fib`：fibrinogen mg/dL
- `abg.panels[]`：FiO₂ 欄位 `fio2` 由 Resp 推得，`fio2_src:'resp'`、`fio2_at`（來源時間）、`fio2_legacy`（舊手動值後備）。連動在 `sv()` 與 `mg()` 執行，冪等（不會造成同步 churn）
- `dy[oid].meds[]`（除 Inf 外每個器官）：`{id,name,route,start,stop,note,active,snapshots:[{id,time,dose}]}`；route ∈ PO/IV/IM/SC/Inhalation；start/stop 是 `HH:MM`
- Neuro snapshot：`cpot_face/body/muscle/vent`（0–2）
- `spec_check:{itemId:bool}`：專科每日 checklist

## 設計模式
- **Snapshot 模式**：一天內多次量測 → `snapshots[{id,time,…}]`，卡片顯示 latest-by-time。
- **Active / Stopped**：⏹ Stop 保留歷史並可 ▶ 重新啟用；✕ Delete 才是永久刪除。
- **Carry-forward（`cfd`）**：新的一天複製 active 項目；**每天會給新 id**（分析時要用名稱分組，不能用 id）。
- **Preset id 是每台裝置隨機的**（`vsSeedDefaults` 用 `ud()`）。用藥只存 `presetId`、劑量即時算，所以跨裝置搬資料一定要重對 id：`impJSON` 用 `presetMerge()` + `remapPresetIds()`（v15.13）。
- **`_` 開頭的 key 是 meta**（如 `values._abgRef`），`syncMon` 會略過。PouchDB 文件頂層不可用 `_` 自訂欄位，所以修改時間叫 `mtime`。

## Migration：`mg(p)`
載入每位病人（包括同步拉下來的）時執行。**新增欄位一律在這裡或用 `x = x || []` 給預設值**，舊資料不可壞。
