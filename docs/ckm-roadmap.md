# Phase 6：心腎代謝症候群（CKM Syndrome）擴充規劃藍圖

本文件記錄本家醫科衛教網站（`famiedunet`）於 **Phase 5：代謝症候群 4 頁套件** 上線後，後續擴充 **心血管－腎臟－代謝症候群（Cardiovascular-Kidney-Metabolic Syndrome, CKM）** 的頁面規劃、互連架構、設計規範與已查證文獻。

---

## 1. 目標與臨床定位

將全站既有的單病衛教模組——**代謝症候群（4 頁）、高血壓、高血脂／降血脂 SDM、心房顫動、糖尿病（4 頁）、肥胖／GLP-1（5 頁）、脂肪肝（MASLD）、慢性腎臟病 CKD（3 頁）**——整合為連續性的 **CKM Stage 0–4 心腎代謝分期照護入口**，協助家醫科診間與病患從單一數值管理進階到整體器官保護（心、腎、肝、代謝）。

---

## 2. 預計新增模組與功能設計

| 順序 | 預計檔名 | 頁面類型（`type`） | 核心功能與互動工具 |
| :--- | :--- | :--- | :--- |
| **1** | `modules/ckm-syndrome.html` | `疾病衛教` | **CKM 總覽與互動分期器**：整合腰圍／BMI、三高、`eGFR` + `UACR` 腎臟熱力圖、既往 ASCVD／心衰竭／心房顫動，即時判定 Stage 0–4；結合台灣本土風險評估（內建 **TwCCCC 10 年冠心病算分**＋國健署「科學算病館 CDRC」導引，並說明與美國 PREVENT 模型之族群與校正定位差異）；提供各分期對應既有模組導流。 |
| **2** | `modules/ckm-meds-sdm.html` | `醫病共享決策 SDM` | **心腎代謝保護核心藥物 SDM**：整合 **SGLT2i、GLP-1 RA / GIP-GLP-1 RA、ns-MRA（Finerenone）、RASi（ACEi／ARB）** 與強化降脂（Statin／Ezetimibe／純 EPA 等）於 CKM Stage 2–4 的實證心腎保護效益、**台灣健保給付條件 vs 自費費用差異**、共病配對矩陣與價值澄清（預設全未勾選、同步 A4 決策單）。 |
| **3**（選配） | `modules/ckm-screening-pathway.html` | `疾病衛教` | **CKM 篩檢與追蹤路徑速查（醫師／個管師導向）**：彙整腰圍、血壓、FPG/HbA1c、血脂、`eGFR`/`UACR`、`FIB-4`（脂肪肝纖維化），以及亞臨床動脈硬化／`NT-proBNP` 篩檢時機與轉診條件。 |

---

## 3. 設計規範與全站同步清單

所有新頁面須嚴格遵守根目錄 `GEMINI.md` 與 `.agents/skills/fm-edu-page/SKILL.md`：

1. **技術與版型**：純靜態單一自包含 HTML（零外部 HTTP CDN）、`lang="zh-Hant-TW"` 台灣繁體中文通用版（無特定院所／醫師／QR Code）、相對路徑連結、原生 `window.print()`。
2. **視覺套色**：
   - 於 `:root` 設定與現有 `metabolic`／`renal-gi` 主題明確區隔的高對比主色（例如深青紫／深海靛藍，白字對比度建議 `≥ 6.5:1`）。
   - **第 ④ 章（非藥物治療／生活處方／價值觀澄清）固定維持翡翠綠** `--lifestyle: #1F7A6E` / `--lifestyle-accent: #2A9D8F` / `--lifestyle-soft: #E9F7F4`。
3. **診間介面與列印**：
   - 網頁 `18px` / `1.72`、左側固定導覽 `230px`＋ScrollSpy、iPad `<= 860px` 與手機 `<= 600px` 響應式、所有輸入框與勾選預設空白／未勾選（無示範資料、無字級切換）。
   - 病患端列印單 `.print-sheet` 維持嚴格 **2 頁 A4**（`15mm` 邊界、靠左對齊、黑白粗框＋`☑`），並於網頁底部附上 `<ol class="ref-list">` PubMed 查證 Vancouver 文獻與 `.ps-footer` 精簡出處。
4. **跨頁雙向互連（僅螢幕視圖，不動既有列印單）**：
   - 與 `modules/metabolic-syndrome.html`（第 ① 章 Stage 0–4 預告直接連往 `ckm-syndrome.html`）
   - 與 `modules/ckd.html`、`modules/ckd-meds-sdm.html`、`modules/diabetes.html`、`modules/hypertension.html`、`modules/dyslipidemia.html`、`modules/obesity-sdm.html`、`modules/masld.html`、`modules/atrial-fibrillation.html`
5. **全站索引與批次列印整合**：
   - `index.html`：新增主題至 `TOPICS`（`group: "metabolic"` 或評估獨立 `ckm` 群組），更新 `resultCount`。
   - `print-hub.html`：同步新增主題至 `TOPICS`，並新增快速組合包 **`❤️‍🩹 CKM 心腎代謝整合包`**（建議預設選取：`ckm-syndrome`、`metabolic-syndrome-diet`、`metabolic-syndrome-exercise`）。
   - `docs/site-architecture.md`：補登檔案階層與 Phase 6 總表。

---

## 4. 關鍵前置查證事項（實作前須確認）

- **健保給付最新公告**：實作 `ckm-meds-sdm.html` 前，須重新核對台灣健保署針對 **SGLT2i、Finerenone、GLP-1 RA** 之最新給付條文與自費區間（含 CKD／HF／T2D 適應症）。
- **風險公式合規原則**：維持不反推未公開常數的原則（例如國健署 CDRC 導引至官方 `cdrc.hpa.gov.tw`；若評估介紹美國 AHA PREVENT 方程式，須以官方公開係數並加註東亞族群校正限制）。
- **所有 PMID 與文獻欄位**：撰寫 `<ol class="ref-list">` 前須逐筆核對 PubMed／DOI，嚴禁猜測或編造。

---

## 5. 已查證核心實證文獻（可直接沿用）

1. Ndumele CE, et al. 2026 AHA/ACC/ADA/ASN Guideline for the Prevention, Detection, Evaluation, and Management of Cardiovascular-Kidney-Metabolic Syndrome. *Circulation*. 2026;154(4):e50-e158. doi:10.1161/CIR.0000000000001453. PMID: 42263157.
2. Chao TH, et al. 2024 Guidelines of the Taiwan Society of Cardiology on the Primary Prevention of Atherosclerotic Cardiovascular Disease - Part I. *Acta Cardiol Sin*. 2024;40(5):479-543. PMID: 39308649.
3. Chien KL, Hsu HC, Su TC, Chang WT, Chen PC, Sung FC, et al. Constructing a point-based prediction model for the risk of coronary artery disease in a Chinese community: a report from a cohort study in Taiwan. *Int J Cardiol*. 2012;157(2):263-268. doi:10.1016/j.ijcard.2012.03.017.
4. Chang HY, Fang HL, Huang CY, et al. Developing and Validating Risk Scores for Predicting Major Cardiovascular Events Using Population Surveys Linked with Electronic Health Insurance Records. *Int J Environ Res Public Health*. 2022;19(3):1319. doi:10.3390/ijerph19031319. PMID: 35162342.
5. 衛生福利部國民健康署. 科學算病館（原慢性疾病風險評估平台 CDRC）：`cdrc.hpa.gov.tw`（註：論文未公開基準置中常數，參閱 *Int J Environ Res Public Health*. 2025 method comment, PMID: 40724180）。
6. Orchard TJ, Temprosa M, Goldberg R, et al. The effect of metformin and intensive lifestyle intervention on the metabolic syndrome: the Diabetes Prevention Program randomized trial. *Ann Intern Med*. 2005;142(8):611-619. PMID: 15838067.
7. 衛生福利部國民健康署. 《116 年全民健康保險代謝症候群防治計畫》（衛授國字第 1150661018 號公告修正、1150661018A 號函轉知）及醫院推動代謝症候群防治規範。
