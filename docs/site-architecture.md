# 家醫科病患衛教網站架構與 GitHub Pages 操作手冊

本文件定義「家醫科病患衛教網站（GitHub Pages 版）」的資訊架構、視覺與列印設計規範（Design System），以及如何透過 Git 與 GitHub Pages 自動化部署與更新。

---

## 1. 網站頁面階層與全站藍圖

網站採「通用版」設計（不含特定院所、醫師或 QR Code 資訊），依循 **Less is more** 原則去除冗詞，專注於**診間即時互動衛教**與**病患帶回 A4 雙面重點列印**。

### 檔案與頁面階層

```text
index.html                              —— 首頁（家醫科臨床分組快速選單、搜尋與待印加入）
├── print-hub.html                      —— 衛教單批次複選列印中心（支援雙面列印分紙） [已完成]
├── modules/hypertension.html           —— 高血壓 (Hypertension)              [已完成]
├── modules/hypertension-meds.html      —— 高血壓藥物治療與用藥安全           [已完成]
├── modules/diabetes.html               —— 糖尿病 (Diabetes)                  [已完成]
├── modules/dyslipidemia.html           —— 高血脂 (Dyslipidemia)              [已完成]
├── modules/dyslipidemia-meds.html      —— 高血脂藥物衛教指南                [已完成]
├── modules/dyslipidemia-meds-sdm.html  —— 進階／自費高血脂藥物 SDM            [已完成]
├── modules/nilemdo.html                —— Nilemdo 寧脂德藥物衛教              [已完成]
├── modules/atrial-fibrillation.html    —— 心房顫動 (AF) 診斷與治療 SDM        [已完成，4 頁 A4 民眾手冊]
├── modules/atrial-fibrillation-pathway.html —— 心房顫動 (AF) 醫師臨床路徑     [已完成，8 頁 A4 醫師決策手冊]
├── modules/gout.html                   —— 高尿酸與痛風 (Gout)                [已完成]
├── modules/masld.html                  —— 脂肪肝 (MASLD)                     [已完成]
├── modules/colonoscopy-prep-sdm.html   —— 大腸鏡清腸藥物 SDM 與使用指導     [已完成]
├── modules/sedated-endoscopy-sdm.html  —— 無痛（舒眠）胃鏡與大腸鏡 SDM        [已完成]
├── modules/ckd.html                    —— 慢性腎臟病 (CKD)                   [已完成]
├── modules/ckd-nutrition.html          —— 慢性腎臟病分期營養攝取建議         [已完成]
├── modules/ckd-meds-sdm.html           —— 慢性腎臟病護腎與自費藥物 SDM       [已完成]
├── modules/diabetes-nutrition.html     —— 糖尿病個人化營養建議               [已完成]
├── modules/diabetes-cgm.html           —— 糖尿病連續血糖監測 CGM 與 AGP 判讀  [已完成]
├── modules/diabetes-exercise.html      —— 糖尿病安全運動處方與指導           [已完成]
├── modules/diabetes-insulin-sickday.html —— 糖尿病胰島素注射、保存與生病日應變 [已完成]
├── modules/diabetes-meds.html            —— 糖尿病藥物全攻略：時機、常見藥名與安全監測 [已完成]
├── modules/diabetes-selfcare.html      —— 糖尿病足部、口腔與心理調適（共照護照） [已完成]
├── modules/osteoporosis.html           —— 骨質疏鬆與骨質缺乏：護骨生活與追蹤 [已完成]
├── modules/osteoporosis-sdm.html       —— 骨質疏鬆與骨密度缺乏治療 SDM       [已完成]
├── modules/sarcopenia.html             —— 肌少症診療建議與增肌生活處方       [已完成]
├── modules/dxa-pathway.html            —— DXA 體組成與骨密度臨床路徑         [已完成]
├── modules/senior-exercise-trainee.html —— 高齡個人化居家運動手冊（受訓者版） [已完成]
├── modules/senior-exercise-instructor.html —— 高齡個人化運動處方系統（指導者版） [已完成]
├── modules/adult-vaccines.html         —— 台灣成人與慢性病疫苗接種指引       [已完成]
├── modules/flu-vaccine-sdm.html        —— 流感疫苗選擇 SDM 與接種注意事項    [已完成]
├── modules/zoster-vaccine.html         —— 帶狀皰疹疫苗接種建議與注意事項     [已完成]
├── modules/ct-contrast-sdm.html        —— 電腦斷層影像檢查對比劑 SDM           [已完成]
├── modules/smoking-cessation.html      —— 戒菸藥物使用與成功攻略衛教           [已完成]
├── modules/obesity-lifestyle.html      —— 肥胖與過重：非藥物治療               [已完成]
├── modules/obesity-sdm.html            —— 肥胖藥物治療共享決策 (SDM)           [已完成]
├── modules/obesity-clinic-intake.html  —— 體重管理門診初診評估單               [已完成]
├── modules/glp1-guide.html             —— GLP-1 腸泌素藥物衛教指南             [已完成]
├── modules/glp1-efficacy.html          —— GLP-1 減重效果與劑量階梯指南         [已完成]
├── modules/metabolic-syndrome.html     —— 代謝症候群總覽與台灣風險計算         [已完成]
├── modules/metabolic-syndrome-diet.html —— 代謝症候群實證飲食指導              [已完成]
├── modules/metabolic-syndrome-exercise.html —— 代謝症候群實證運動指導          [已完成]
├── modules/metabolic-syndrome-supplements.html —— 代謝症候群實證保健食品指南   [已完成]
└── modules/insomnia-cbti.html          —— 睡眠障礙與失眠認知行為治療 (CBT-I) [已完成，4 頁 A4 居家實作手冊]
```

### 首頁臨床分組與批次列印中心架構（`index.html` & `print-hub.html`）

- **臨床群組分區（`CLINICAL_GROUPS`）**：依家醫科門診高頻情境分為六大區：`🩺 三高與心血管代謝`、`⚖️ 體重管理與肥胖照護`、`🫘 腎臟泌尿與肝膽腸胃`、`🦴 骨關節與高齡照護`、`🌙 睡眠障礙與身心調適`、`💉 成人疫苗與預防保健`。
- **頁面類型（`CONTENT_TYPES`）**：`疾病衛教`、`營養專篇`、`醫病共享決策 SDM`、`疫苗專區`。
- **搜尋與快速操作**：首頁支援 `/` 鍵快速聚焦搜尋（中英文縮寫、藥名與口訣），卡片提供「開啟衛教 →」與「＋ 加入待印」快速帶入批次列印中心。
- **批次複選列印（`print-hub.html`）**：支援搜尋（`/` 鍵聚焦、`Esc` 清除）、群組與類型篩選、13 組可疊加／點擊取消之常用診間組合包、各組全選與拖曳排序，並自動將各主題專屬 `:root` 色票與 `.print-sheet` 隔離彙整。列印版本整合為兩種：①「**標準精簡版（省紙推薦）**」（僅針對含 `.ps-page-*` 分頁容器之頁面微縮維持原定偶數頁；無分頁容器之流式多頁手冊如心房顫動臨床路徑不套用縮放並依實測高度估算頁數）、②「**長者友善大字版（`?mode=senior`）**」（`16pt` 大字單欄、寬表轉卡片、不受 2 頁限制、單份 ≥ 12 頁提醒）；搭配獨立「**雙面列印防混頁**」勾選（預設開啟：標準版流式手冊奇數頁補留白分紙頁、長者大字版單數頁補回診提問筆記頁；單面印表機可取消省紙，舊網址 `?mode=blank` 自動對應至標準精簡版）。特殊模組標記「醫師路徑／空白評估表／需單頁設定」並附 `↗` 另開單頁連結，與首頁透過 `sessionStorage` 及網址參數雙向同步待印清單。
- **新增主題步驟**：
  1. 依 `templates/topic-template.html` 與 `SKILL.md` 對應頁面類型規範建立 `modules/<topic>.html`。
  2. 在 `index.html` 的 `TOPICS` 與 `print-hub.html` 的 `TOPICS` 陣列新增一筆物件（含 `group`、`type` 與 `href: "modules/<topic>.html"`）。
  3. 若為既有疾病之延伸專題或 SDM，於對應主疾病頁面加入互連入口。
  4. 同步更新本文件下表並 `git push`。

### 全站衛教主題、實證指引與核心亮點

| 階段 | 分類 | 類型 | 主題 | 參考核心實證指引 | 核心亮點 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | 三高與心血管 | 疾病衛教 | **高血壓** | 2022 TSOC / THS 高血壓治療指引 | **S-ABCDE** 六大面向、外食減鈉、DASH 得舒飲食、規律運動 |
| **Phase 6** | 三高與心血管 | 疾病衛教 | **高血壓藥物治療與用藥安全** | 2022 TSOC / THS／Ettehad *Lancet* 2016／2025 AHA/ACC／FDA | 用藥時機與目標互動評估器、SVG 停藥反彈圖與 5 大迷思破解、台灣常見中文商品名（脈優／得安穩／易安穩等）即時搜尋、明確拆分嚴重藥物反應 vs. 高血壓急症 |
| Phase 2 | 內分泌與代謝 | 疾病衛教 | 糖尿病 | DAROC 糖尿病臨床照護指引 | ABC 目標（A1c/BP/LDL）、空腹低血糖防呆判讀、SMBG 頻率與配對差值、211 餐盤、Acarbose 例外急救、生病日紅旗與年度 6 大篩檢 |
| **Phase 6** | 內分泌與代謝 | 疾病衛教 | **糖尿病藥物全攻略** | DAROC / ADA 2025-2026 / TFDA / 健保 5.1 / ACR / ASA | 用藥時機目的與長期迷思、8 大類＋複方台灣常見中文商品名（含 Metformin 一般 vs 緩釋）、口服 vs 針劑、健保 5.1（2025/03 SGLT2i 擴大＋2027/01 胰妥讚放寬）vs 自費、顯影劑／大腸鏡／麻醉／生病日停藥速查、SMBG 分層建議與低血糖 15-15 |
| Phase 2 | 三高與心血管 | 疾病衛教 | 高血脂 | 台灣血脂管理臨床路徑共識 | 減少飽和／反式脂肪、水溶性膳食纖維、減重、戒菸、純 EPA (Vascepa) vs Omacor 魚油比較與有氧運動 |
| **Phase 6** | 三高與心血管 | 疾病衛教 | **高血脂藥物衛教指南** | 台灣血脂管理臨床路徑共識／2026/09 健保新制／CTT／REDUCE-IT | 用藥時機與 6 級目標判讀器、白話 CTT 護心實證、台灣常見中文商品名範例、停藥與紅麴／燕麥迷思、純 EPA vs 混合 EPA+DHA 魚油比較、副作用真相與食物交互作用（葡萄柚／柚子・紅麴・燕麥・酒精） |
| **Phase 3** | 三高與心血管 | 醫病共享決策 SDM | **進階／自費高血脂藥物 SDM** | 台灣血脂管理臨床路徑共識／健保署規範 | 比較 PCSK9i（瑞百安／保脂通）、Inclisiran（樂脂益，2026/12 起與 PCSK9i 三擇一納健保）與 Nilemdo（寧脂德口服），含 2026/09 血脂 6 級分層、LDL-C > 100 事前審查與價值澄清 |
| **Phase 3** | 三高與心血管 | 疾病衛教 | **Nilemdo 寧脂德藥物衛教** | CLEAR Outcomes (NEJM 2023)／台灣共識 | 肝臟專一活化避開 Statin 肌肉痛、單用約降 21%、併 Statin 再降 17–18%、搭 Ezetimibe 共降約 38%、痛風／肌腱／Simvastatin 上限安全檢核與追蹤 |
| **Phase 4** | 三高與心血管 | 醫病共享決策 SDM | **心房顫動 (AF) 診斷與治療 SDM** | 2024 ESC AF-CARE / 2023 ACC/AHA / TSOC·THRS | 4 步驟確診、CHA₂DS₂-VA 即時算分、DOAC／Warfarin／LAAO 與心率／節律／消融 (PFA) SDM、減重 ≥10%＋限酒＋OSA 篩檢 |
| **Phase 4** | 三高與心血管 | 疾病衛教 | **心房顫動 (AF) 醫師臨床路徑 (Clinical Pathway)** | 2024 ESC AF-CARE / 2023 ACC/AHA / 2021 EHRA / 健保規範 | Rate vs. Rhythm 分流、藥物 vs. 消融／LAAO、AAD 依 SHD 分流、CG CrCl／CKD 分層 DOAC 調量、強效 P-gp 列表、台灣健保給付查詢與 Lixiana 15mg 專區 |
| Phase 2 | 內分泌與代謝 | 疾病衛教 | 高尿酸與痛風 | 台灣痛風與高尿酸血症診治指引 | 足量飲水、戒果糖含糖飲與啤酒、高普林紅綠燈飲食、漸進減重 |
| Phase 2 | 肝膽腸胃 | 疾病衛教 | 脂肪肝 (MASLD) | TASL / 國際 MASLD 指引 | 減重 5–10%、地中海飲食、戒手搖含糖飲、有氧＋肌力訓練 |
| **Phase 3** | 肝膽腸胃 | 醫病共享決策 SDM | **大腸鏡清腸藥物 SDM 與使用指導** | 消化系內視鏡清腸指引／藥品仿單 | 比較 Fulisay、Bowklean 與 GI Klean 安全性及自費差異，含低渣飲食、上午／下午專屬時間表與慢性病藥提醒（含 SGLT2i 停藥 3–4 天） |
| **Phase 3** | 肝膽腸胃 | 醫病共享決策 SDM | **無痛（舒眠）胃鏡與大腸鏡 SDM** | 台灣消化系內視鏡／麻醉醫學會共識 | 比較一般清醒與無痛舒眠麻醉，含 ASA 高風險、自費差異、最後禁水時限與親友陪同 24 時禁駕鐵則 |
| Phase 2 | 腎臟泌尿 | 疾病衛教 | 慢性腎臟病 (CKD) | TSN / KDIGO 腎臟病指引 | 分期調整蛋白／鈉／磷／鉀、充足飲水、避免腎毒性止痛藥與偏方 |
| **Phase 3** | 腎臟泌尿 | 營養專篇 | **慢性腎臟病分期營養攝取建議** | KDIGO 2024 / KDOQI / 國健署飲食指引 | 依期別試算每日蛋白質與熱量、禁用低鈉鹽、無機磷與川燙去鉀實戰 |
| **Phase 3** | 腎臟泌尿 | 醫病共享決策 SDM | **慢性腎臟病護腎與自費藥物 SDM** | KDIGO 2024 / FLOW / 台灣健保給付規範 | SGLT2i、Finerenone（尚未納健保自費）、AST-120、Semaglutide 實證效益、健保／自費差異與價值澄清 |
| **Phase 3** | 內分泌與代謝 | 營養專篇 | **糖尿病個人化營養建議** | DAROC / ADA 營養照護指引 | 211 餐盤與進食順序、熱量／醣類份數試算（含高齡分層防過高）、營養標示總碳水÷15、乳品 12g 乳糖、點心換算與台灣外食實戰 |
| **Phase 3** | 內分泌與代謝 | 疾病衛教 | **糖尿病連續血糖監測 (CGM) 與 AGP 判讀** | ADA 2025/2026 糖尿病標準／DAROC 指引 | TIR／TBR／%CV／GMI 診間即時 AGP 判讀器（一般・高齡・懷孕 63–140 標準）、五步驟調藥參考、趨勢箭頭、壓迫性假低血糖與暖機配戴照護 |
| **Phase 3** | 內分泌與代謝 | 疾病衛教 | **糖尿病安全運動處方與指導** | ADA 2025 糖尿病標準／ACSM／DAROC | 每坐 30 分起身、≥ 150 分有氧＋2–3 天肌力、動前血糖判讀器（含 SGLT2i 酮酸提醒）、視網膜分期調整、延遲性低血糖與 Acarbose 急救 |
| **Phase 6** | 內分泌與代謝 | 疾病衛教 | **糖尿病胰島素注射、保存與生病日應變** | DAROC / ADA 2025 / 台灣仿單 | 破除迷思、筆針 6 步驟、純 SVG 腹部輪替圖、台灣常見筆針保存天數（28/42/56 天）、漏打查詢、生病日法則／SADMANS、DKA/eDKA/HHS 與注射型升糖素（註明鼻噴式台灣未上市） |
| **Phase 6** | 內分泌與代謝 | 疾病衛教 | **糖尿病足部、口腔與心理調適（共照護照）** | 國健署《糖尿病與我》/ ADCES7 / 健保規範 | 護足 7 守則與風險自檢、健保每 90 天洗牙、DDS-2 控糖壓力自評、開車 ≥ 90 與旅遊隨身準備、共照網每季 vs 年度 6 大檢查護照表 |
| **Phase 4** | 骨關節與骨鬆 | 疾病衛教 | **骨質疏鬆與骨質缺乏：護骨生活與追蹤指南** | TOA 指引／Gourlay NEJM 2012／Strong, Steady & Straight | 中軸骨 DXA vs 足跟超音波、T/Z 值與 FRAX 分流、無須用藥骨質缺乏分層追蹤（5–10/3–5/1–2 年）、一日 1,000 mg 補鈣菜單、三維運動處方與轉介紅旗 |
| **Phase 3** | 骨關節與骨鬆 | 醫病共享決策 SDM | **骨質疏鬆與骨密度缺乏治療 SDM** | 中華民國骨質疏鬆症學會指引／2025/03 健保規範 | DXA/FRAX 快速分流、五大選項比較（含骨維壯／晚期 CKD 低血鈣／SERM 與骨穩限制）、2025/03 初級預防與手腕上臂擴大給付、停針反彈與牙科把關 |
| **Phase 3** | 骨關節與骨鬆 | 疾病衛教 | **肌少症診療建議與增肌處方** | AWGS 2025 亞洲肌少症共識 | 50–64 歲／≥ 65 歲分齡握力與 ASMI/BMI 標準、SARC-F 判讀、漸進式阻抗運動＋三餐均分優質蛋白質 |
| **Phase 6** | 骨關節與骨鬆 | 疾病衛教 | **DXA 體組成與骨密度臨床路徑 (Clinical Pathway)** | AWGS 2025 / ISCD 2023 / 2025 台灣成人骨鬆指引 / 衛福部體位標準 | 6 步驟循序路徑、純 SVG 決策樹、ISCD 腰椎節段落差 >1.0 SD 品管與 LSC、可收合縱向追蹤顯著差異判定專區（ISCD BMD/體組成 LSC × 身高/握力/步速/起坐/SPPB MCID）、T2DM −0.5 校正、VFA、極高風險 7 準則、AWGS 2025 分齡判讀、FMI/A-G/VAT、KDIGO 2024 CKD 蛋白基準 0.8／上限 1.3 警語、整合中文報告／SOAP／2 頁 A4 處方單（選配準則附錄） |
| **Phase 4** | 骨關節與骨鬆 | 疾病衛教 | **高齡個人化居家運動手冊（受訓者版）** | VIVIFRAIL / OTAGO 2024 / FaME | 支援指導者 URL 帶入與 3 步驟自選、三層量化目標、純 SVG 動作圖文與退進階、3 級費力檢核、雙模式原生 A4 列印與文獻引用開關 |
| **Phase 4** | 骨關節與骨鬆 | 疾病衛教 | **高齡個人化運動處方系統（運動指導者版）** | VIVIFRAIL / OTAGO 2024 / FaME | 13 項絕對禁忌鎖定、3 層彈性評估（免全測）、5 訓練目的智慧融合＋手動微調、教學口令／錯誤修正、一鍵同步受訓者連結、雙模式 A4 列印與文獻引用開關 |
| **Phase 3** | 預防保健與疫苗 | 疫苗專區 | **台灣成人與慢性病疫苗接種指引** | 台灣疾管署 CDC／ACIP 成人預防接種指引 | 涵蓋 2026 肺鏈 PCV20/21 一劑新制、115 年三價流感與加強型擴大、糖尿病／心肺腎肝／免疫低下專屬處方、RSV、Tdap、B/A 肝與個人評估器 |
| **Phase 3** | 預防保健與疫苗 | 醫病共享決策 SDM | **流感疫苗選擇 SDM 與注意事項** | 台灣疾管署 ACIP 流感疫苗指引 | 115 年全面三價，比較雞蛋培養、輔流威護細胞培養、輔流禦佐劑加強型與菲優達高劑量差異、50–64 歲公費、2027/01/05 加強型擴大與接種照護 |
| **Phase 3** | 預防保健與疫苗 | 疫苗專區 | **帶狀皰疹疫苗接種建議與注意事項** | 台灣皮蛇防治／ACIP 成人疫苗指引 | 重組次單位疫苗 (RZV) 兩劑間隔 2–6 個月、50 歲以上與高風險建議、自費補助與 1–3 天反應照護 |
| **Phase 3** | 預防保健與疫苗 | 醫病共享決策 SDM | **電腦斷層影像檢查對比劑 SDM** | 台灣放射線醫學會含碘對比劑使用共識 | 比較健保非離子性低滲透壓、自費等滲透壓與替代影像；eGFR／Metformin 判讀、海鮮過敏迷思釐清與哺乳原則 |
| **Phase 3** | 預防保健與疫苗 | 疾病衛教 | **戒菸藥物使用與成功攻略衛教** | 國健署二代戒菸服務／臨床戒菸實證 | 涵蓋 NRT 四劑型（貼片・口嚼錠・口含錠・噴霧）、Varenicline（戒必適／學名藥）與 Bupropion 劑量試算、禁忌處理及提高成功率 4D 策略 |
| **Phase 3** | 體重管理與肥胖 | 疾病衛教 | **肥胖與過重：非藥物治療** | 2026 台灣成人肥胖臨床照護指引 | BMI/WHtR 新分期、211 餐盤、蛋白質 1.2–1.6 g/kg 護肌（CKD 例外）、有氧 150–300 分＋阻力 ≥2 天與防復胖 |
| **Phase 3** | 體重管理與肥胖 | 醫病共享決策 SDM | **肥胖藥物治療共享決策 (SDM)** | 2026 台灣成人肥胖臨床照護指引 | ORCD 共病配對、週纖達 vs 猛健樂對決（含避孕藥影響）、相對費用 `$`–`$$$`、3–6 月檢核 ≥5% 與護肌基礎 |
| **Phase 3** | 體重管理與肥胖 | 疾病衛教 | **體重管理門診初診評估單** | 2026 台灣成人肥胖臨床照護指引 | 5A 去污名問診、16 項 ORCD 與 ROS、致胖藥物核對、STOP-Bang / FIB-4 計算機、雙用途空白或數位列印 |
| **Phase 3** | 體重管理與肥胖 | 疾病衛教 | **GLP-1 腸泌素藥物衛教指南** | 2026 台灣指引暨 TFDA 仿單 | 台灣 5 款腸泌素注射步驟（排氣・5/6 秒收針）、保存漏打規則、GI 緩解、護肌防肌少、NAION 護眼與避孕術前警訊 |
| **Phase 3** | 體重管理與肥胖 | 疾病衛教 | **GLP-1 減重效果與劑量階梯** | 2026 指引暨 SURMOUNT/STEP 實證 | 非糖尿病 vs 糖友實證減重試算、每 4 週階梯調藥、七至八分飽與 30 mL/kg 補水、有氧 250–300 分＋阻力處方 |
| **Phase 5** | 內分泌與代謝 | 疾病衛教 | **代謝症候群總覽與風險評估** | 國健署 116 年計畫／2024 TSOC Table 4／2026 CKM | 5 項指標判讀、內建 TwCCCC 10 年冠心病算分＋科學算病館導引、醫學中心納管與 CKM 分期預告、藥物與紅旗警訊 |
| **Phase 5** | 內分泌與代謝 | 營養專篇 | **代謝症候群實證飲食指導** | DPP／PREDIMED／DASH4D／TEA／2024 TSOC／NEJM 2022 | Mifflin-St Jeor 熱量與 211 試算、四大實證飲食比較、食物紅綠燈與外食替換、16:8 斷食迷思破解與 PubMed 出處 |
| **Phase 5** | 內分泌與代謝 | 疾病衛教 | **代謝症候群實證運動指導** | WHO 2020／ACSM 2022／STRRIDE／2026 iScience NMA | FITT-VP 心率與 β 阻斷劑 RPE 換算、單一首選有氧決策、48 小時法則、每 30 分鐘打斷久坐與 7 天追蹤表 |
| **Phase 5** | 內分泌與代謝 | 營養專篇 | **代謝症候群實證保健食品指南** | NIH／ADA 2026／EFSA 2025／ILEP／TFDA 小綠人 | 小綠人雙軌辨識、10 大成分實證紅綠燈、處方藥指引對照（Metformin／GLP-1／SGLT2i／Statin）、交互作用自檢器與原型食物替代 |
| **Phase 5** | 睡眠與身心 | 疾病衛教 | **睡眠障礙與失眠認知行為治療 (CBT-I)** | ACP／AASM 慢性失眠指引／《失眠可以自療》／臺灣心理健康發展協會 | **7 大臨床情境複選實證配對**、**9 大模組醫師自由勾選客製化列印**（未勾預設完整 **4 頁 A4 手冊**）、睡眠效率 (SE) 自評、10 大迷思破解、矛盾意向法、刺激控制、24 小時作息試算器、三大放鬆訓練（含腹式呼吸引導器與 PMR 14 動作）、7 天睡眠日記與簡易資料來源 |

> **註：代謝症候群 4 頁雙版本切換機制**：上述 4 個 Phase 5 模組皆內建「**一般衛教版（病患好懂，預設）**／**專業實證版（醫師 EBM）**」同頁即時切換（含桌機左側欄、頁首切換列與行動版頂部按鈕），透過 `sessionStorage` 與網址參數 `?mode=general`／`?mode=pro` 跨頁記憶閱讀模式，切換時完整保留已輸入之計算數值與勾選狀態，且兩種模式下 A4 雙頁列印單皆穩定輸出為 2 頁。

### 後續擴充規劃（Phase 6：CKM 心腎代謝症候群）

完整藍圖、預計模組設計、跨頁互連與前置查證事項請見 [ckm-roadmap.md](ckm-roadmap.md)。規劃重點包含：
- `modules/ckm-syndrome.html`（`疾病衛教`）：Stage 0–4 互動分期器（整合腰圍／三高／`eGFR` + `UACR` 熱力圖／CVD）與台灣風險評估銜接。
- `modules/ckm-meds-sdm.html`（`醫病共享決策 SDM`）：SGLT2i、GLP-1 RA、Finerenone、RASi 與降脂於心腎保護之健保／自費比較與價值澄清。
- `modules/ckm-screening-pathway.html`（選配，醫師／個管師端）：CKM 篩檢與追蹤頻率速查（含 FIB-4、NT-proBNP 篩檢時機）。

---

## 2. 視覺、導覽與列印設計系統（Design System）

### 色彩規範（CSS Design Tokens）

| 用途 | Token | 色碼 | 說明 |
| :--- | :--- | :--- | :--- |
| 醫療主色（深藍） | `--primary` | `#1B4965` | 左側導覽高亮、醫療區塊、列印主按鈕 |
| 主色淺底 | `--primary-soft` | `#EDF4F8` | 資訊卡片底色、量測步驟區 |
| **非藥物治療主色（翠綠）** | `--lifestyle` | `#1F7A6E` | 專用於非藥物治療強化區標題與邊框 |
| **非藥物治療輔色** | `--lifestyle-accent` | `#2A9D8F` | 互動開關與優先目標徽章 |
| **非藥物治療淺底** | `--lifestyle-soft` | `#E9F7F4` | 非藥物治療卡片背景 |
| 警示琥珀 / 高風險紅 | `--warn` / `--danger` | `#B45309` / `#B91C1C` | 數值分期警示與緊急就醫紅旗警訊 |
| 正文深黑（WCAG AAA） | `--text` | `#111827` | 確保長者高對比閱讀（≥ 7:1） |
| 次要深灰 / 邊框 | `--muted` / `--border` | `#374151` / `#94A3B8` | 確保小字與框線皆達 WCAG AA/AAA 對比 |

### 高齡友善實證設計依據（網頁 ＋ 列印）

1. **美國國家高齡研究所（NIA）**：列印正文採 **12–14 pt**、充裕行距、高對比深黑字配無眩光淺底、避免內文使用反白字。
2. **台灣高齡友善衛教文宣原則（衛福部國健署）**：採無襯線黑體（微軟正黑體／思源黑體）、列印主標題 `20pt`、區塊標題 `15pt`、正文 `12–13pt`（行距 `1.5–1.6`）、頁尾 `10.5pt`、紙張四周留白 **`15mm`**、全面**靠左對齊**，重要標籤採白底黑粗框標註。
3. **W3C WAI / WCAG 2.1–2.2**：網頁基準字級 **`18px`**（相對 `rem` 支援 200%–400% 縮放）、行高 **`1.72`**、字距 `0.02em`、高對比色票，以及按鈕與核取方塊點選熱區 **`≥ 44px`**。

### 診間介面互動與操作原則

- **左側固定導覽列 ＋ ScrollSpy ＋ 返回首頁**：桌面版固定於畫面左側（`width: 230px`），捲動時即時高亮目前章節，底部提供「🖨️ 列印 A4 重點單」與「← 返回衛教首頁」按鈕；窄螢幕（`<= 860px`）自動轉為頂部導覽列。
- **瀏覽器原生縮放與列印**：直接使用瀏覽器 `Ctrl + +`（或 `Ctrl + 滾輪`）縮放；點選「🖨️ 列印 A4 重點單」直接呼叫原生 `window.print()`，無沙盒彈窗限制。
- **不預設示範資料**：數值判讀輸入框與生活目標勾選初始皆為空白／未勾選。
- **專案永久規範**：所有規範已固化於根目錄 [GEMINI.md](../GEMINI.md)、[.agents/skills/fm-edu-page/SKILL.md](../.agents/skills/fm-edu-page/SKILL.md) 與範本 [topic-template.html](../templates/topic-template.html)。

---

## 3. GitHub Pages 部署與日常自動化更新手冊

### 初次上線設定（一次性）

1. 在 GitHub 建立新 Repository（建議設為 **Public**，即可免費使用 GitHub Pages）。
2. 將本資料夾內容推送至遠端 `main` 分支：
   ```powershell
   git remote add origin https://github.com/<您的帳號>/<倉庫名稱>.git
   git push -u origin main
   ```
3. 進入 GitHub Repository 的 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main`，資料夾選擇 `/ (root)`，點選 **Save**。
4. 等待約 30–60 秒後，上方會顯示正式網址：
   `https://<您的帳號>.github.io/<倉庫名稱>/`

### 日後更新流程（自動化）

未來任何文字修改、新增衛教主題或調整排版後，只需執行：
```powershell
git add -A
git commit -m "更新衛教內容"
git push
```
GitHub Pages 會自動重新發布，約 15–30 秒後全站同步生效。

### 診間列印 A4 設定（長者友善大字體 2 頁版）

1. **紙張大小**：`A4`、方向：`直向 (Portrait)`（可勾選雙面列印，沿長邊翻面）。
2. **頁首與頁尾**：請**取消勾選「頁首與頁尾 (Headers and footers)」**，維持版面乾淨。
3. **背景圖形**：建議勾選（黑白雷射印表機亦已保留粗框與 `☑` 標註，清晰可辨）。
