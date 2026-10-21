# Clinical Rules

> 改這頁的任何公式或門檻：開 issue（label `clinical-logic`）、附依據，並同步更新本頁。

## Fluid balance（最容易被改壞）
同一公式重複在 **4 個地方**：`rRenal`（畫面）、`cB`（累積）、`psDay`（handoff）、`cellRenal`（列印/趨勢，兩個版本）。**改一處就要改四處。**

```
effective intake = (manual In 或 0) + spVol(nutr)        // 只有 Self prepared 計入
balance          = effective intake − UO − active drains − CRRT UF − stool + transfusion*
```
- **EN / PN 體積不計入 intake**（已含在手動 In 中，避免重複計算）
- **`is24h` 只管累積值**：`snap24h()` 只取標記 24h 的 snapshot（latest-wins，不加總）。只有 shift 部分記錄的那天，在 24h 記錄出現前不進累積。當天畫面上的 balance 仍顯示最新值。
- \* 輸血只在 massive 日計入（見下）

## Transfusion / MTP
- 產品：PRBC · Platelets · FFP · Cryoprecipitate · WBC · **Whole blood (WB)**（v15.10）
- 當日紅血球單位（**PRBC + WB**）≥ 10 → 自動標記 massive，可手動覆寫（Count / Don't count / auto）
- Massive 日估算體積進 intake：PRBC 300 · FFP 250 · Plt 250 · Cryo 15 · WBC 300 · **WB 250**（台灣 1U 全血）mL／單位
- 顯示整個 ICU stay 的各產品累積量

## Coagulation
- **Fibrinogen**（v15.10，mg/dL）：參考 200–400；**< 150 標紅**，150–199 或 > 400 為警示色。出現在 Heme 監測、Hematology trend、每日列印與文字匯出。

## Hemodynamics
- **VIS** 只計 `active` 的藥物（停掉的升壓劑不灌分數，board 同步）
- ScvO₂ < 70% 標紅；CRT normal / abnormal
- CI 監測方法：PA cath / PiCCO / FloTrac / ProAQT / ICON / Starling / Echo；PiCCO 另有 GEDI / EVLWI

## Resp
- Support：RA · NC · HFNC · NRM · FM · NIPPV · MV（MV 另有 8 種 mode）
- P/F 對 PEEP 圖含 ARDS 嚴重度分帶

## Acid-base
6-step：Winters、AG、Δ/Δ、P/F、A-a

**ABG 的 FiO₂ 不再手動輸入**（v15.10），一律由 Resp 推得，供 P/F、SOFA-2 使用（`respFiAt` / `abgLinkFiO2`）：
1. 當天、ABG 時間當下或之前最近一筆 Resp snapshot 的 FiO₂
2. 當天沒有任何 FiO₂ snapshot、只有 monitor 值 → 用當天 monitor
3. 前一天最後一筆（或前一天 monitor）
4. 當天 ABG 時間之後的第一筆

舊資料中手動輸入過 FiO₂ 的 panel 保持原值；一旦被編輯就改為由 Resp 連動（舊值留作 `fio2_legacy` 後備）。改 Resp 的 FiO₂，下次存檔時所有連動的 ABG 會跟著更新。

## Renal
KDIGO staging（Cr 對 baseline、UO mL/kg/h）；RRT：CRRT / HD / SLED

## Severity
**SOFA-2**（Ranzani et al., JAMA 2025;334:2090-103, doi:10.1001/jama.2025.20516）：6 系統各 0–4，總分 0–24，切點依原文 Table 2。

## Neuro
- GCS、RASS
- **GCS-T**（v15.10.1 修正）：勾選「Intubated / Tracheostomy」時 V 不計分，總分 = **E + M**，標示 T（E1 VT M1 = **2T**，範圍 2T–10T）。共用函式 `gcsTotal()`。顏色分級沿用舊門檻（T 分數 +1 後比較 ≤8 紅、≤12 黃）。
- **SOFA-2 腦部分數維持原算法**（插管時 V 以 1 計，即 E + 1 + M），見 `sofaBrain()`；這是刻意保留，改動需另開 clinical-logic issue
- **CPOT**：4 項各 0–2，總分 0–8，需 4 項齊全，**≥ 3 標紅**；`0` 是有效分數。第 4 項隨 Intubated 切換「Ventilator compliance ↔ Vocalization」，只改文字不改分數。

## Nutrition
- NRS-2002
- EN 自動 kcal/protein = preset 密度 × 每日體積（continuous：rate × 24；bolus：bolus_vol × freq）
- PN 自動 kcal/protein = 密度 × volume_ml
- 4 類 route：EN tube（NG/OG/ND/NJ/PEG/PEJ）· PO · PN（PICC/CVP/Peripheral IV）· Self prepared
- 排便量計入 output

## Infection
- 抗生素名稱 preset 庫；未知名稱以 Damerau-Levenshtein 相似度 **≥ 0.75** 提示「Did you mean…」（0.72 會讓 Tigecycline 誤指 Minocycline）
- **劑量故意不預填**（猜測劑量有風險），由第一次輸入學習

## Disposition
- Ward / RCC / Expired / Terminal
- ICU LOS = dischargeDate − admitDate + 1（含首尾）
- 出院後灰色保留 2 天可 Reactivate，之後從畫面隱藏但資料保留供 QC
