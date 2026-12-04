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
- **引流與 CRRT UF 也有 `is24h`**（v15.13，absent ⇒ true）：同一天內多筆 entry 加總，但只加 24h entry（`drTotal` / `ufTotal`）。白天第二次查房記的量要取消勾選成 shift，否則會被隔天早上的 24h 數字再算一次。shift 只顯示（`drShift` / `ufShift`、「shift」標記），不進任何 balance。新 entry 預設跟著當天最後一筆 I/O snapshot 的 24h / shift。v15.14 起大便量（`stoolOut` / `stoolShift`）也照同樣規則。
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

- **VNERi**（v15.15，Goury 2025 / 2026）= DAP / (NE µg/kg/min **bitartrate** × HR)，只在 NE 輸注時顯示。每個 hemo snapshot 的 DBP、HR 配上同時間（或之前最近）的 NE 劑量（`neDoseAt`，多條 NE 加總）。< 2.6 為 Low。
- 鹽類：`S.neSalt`（`base` 預設 / `bitartrate`），base ×2 換成 bitartrate（1 mg base ≈ 2 mg bitartrate），否則 2.6 不能直接比。2.6 是單一 cohort 導出、未外部驗證，只當提示，不當觸發條件。
## Resp
- Support：RA · NC · HFNC · NRM · FM · NIPPV · MV（MV 另有 8 種 mode）
- P/F 對 PEEP 圖含 ARDS 嚴重度分帶
- **設定延續**（v15.13，`respCarry`）：開新的一天時，以前一天最後的設定建一筆 00:00 的 carried snapshot。MV 帶 mode、FiO₂、PEEP、Vt、P-insp、RR；NIPPV 帶 FiO₂、PEEP、P-insp；其他只帶 support type + FiO₂。SpO₂ 不帶。拔管後要記得更新，否則會一直顯示 MV

## Acid-base
6-step：Winters、AG、Δ/Δ、P/F、A-a

**ABG 的 FiO₂ 不再手動輸入**（v15.10），一律由 Resp 推得，供 P/F、SOFA-2 使用（`respFiAt` / `abgLinkFiO2`）：
1. 當天、ABG 時間當下或之前最近一筆 Resp snapshot 的 FiO₂
2. 當天沒有任何 FiO₂ snapshot、只有 monitor 值 → 用當天 monitor
3. 前一天最後一筆（或前一天 monitor）
4. 當天 ABG 時間之後的第一筆

舊資料中手動輸入過 FiO₂ 的 panel 保持原值；一旦被編輯就改為由 Resp 連動（舊值留作 `fio2_legacy` 後備）。改 Resp 的 FiO₂，下次存檔時所有連動的 ABG 會跟著更新。

## Renal
KDIGO staging（Cr 對 baseline、UO mL/kg/h）；RRT：CRRT / HD / SLED / PD（v15.14；KDIGO stage 3、SOFA kidney 4；PD 的 UF 視窗只記 net UF）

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

## PharmD review（v15.12.0）
- **篩檢、不給劑量**：規則以一般藥理撰寫，**不收錄任何受版權保護手冊的內容**（repo 公開）。完整劑量審核走 consult block → Claude（icu-pharmd skill）
- 藥名比對：字典列（學名 + 台灣商品名）；多列命中時重疊取最長 span（Ampicillin/sulbactam → 組合列；Tramadol/acetaminophen → 兩者皆取）。吸入 / 外用 / flush / lock、口服或灌腸 vancomycin 不套用全身規則
- CrCl：Cockcroft-Gault（Cr mg/dL，女性 ×0.85）；有身高時 ABW < IBW 用 ABW、≤ 120% IBW 用 IBW（Devine）、> 120% 用 AdjBW = IBW + 0.4(ABW − IBW)
- Cr 不穩定：KDIGO > 0 或與前一筆差 ≥ 0.3。上升 → CG 高估（窄治療指數藥取低檔，抗感染藥保留全劑量、48 h 再評估）；下降 → 可能低估；**3 天內停 RRT → 不可解讀**
- CRRT：估計清除率 = 總 effluent (mL/h) ÷ 60，與各藥的 renal-review 閾值比較；HD / SLED 一律 HIGH（注意透析時機）；PD 一律 HIGH（continuous、低清除率，用 PD 專屬劑量）
- 新抗感染藥前 24–48 h 不減 loading / 首劑（aciclovir、hemato 類除外）
- 檢驗值回看 2 天（K、Mg、QTc、Plt、肝功能…）；Mg < 1.0 視為 mmol/L × 2.43
- 門檻：QTc ≥ 500、K < 3.5、Mg < 1.7 mg/dL、K ≥ 5.5、AST/ALT > 120、bili > 2、Plt < 50 / < 100、HIT = 較前 10 天最高值下降 ≥ 50%、linezolid ≥ 10 天（腎功能差 ≥ 5 天）、ARC = CrCl ≥ 130
- 交互作用：MAOI（linezolid、methylene blue）+ 強 serotonergic = HIGH（+ fentanyl / ondansetron 只 info）；強 CYP3A4 抑制劑 + tacrolimus / ciclosporin / simvastatin / colchicine / DOAC / ticagrelor = HIGH；inducer + azole / DOAC / ticagrelor / CNI = HIGH；carbapenem + valproate = HIGH
- 新欄位：身高（病人）、AST / ALT / Albumin（Heme）、QTc（Hemo）、CRRT total effluent（UF snapshot）；皆可空白，舊資料不需 migration

## Events（v15.14）
- Day D 的 **last 8 h** 與 D+1 的 **last 24 h** 是一對，以共用的 `link` id 連結（`evSync`）。新增、編輯、刪除任一邊，另一邊同步；回頭改舊日期也一樣。
- 只對日曆上相鄰、且已存在的那天同步；隔天還沒建立時，由 `cfd` 開新一天時複製。
- 改 last 24 h 也會寫進前一天的 last 8 h（使用者要求的雙向規則），即使該 event 其實發生在第二次查房之後。

## Disposition
- Ward / RCC / Expired / Terminal
- ICU LOS = dischargeDate − admitDate + 1（含首尾）
- 出院後灰色保留 2 天可 Reactivate，之後從畫面隱藏但資料保留供 QC
