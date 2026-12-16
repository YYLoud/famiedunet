# 家醫科病患衛教網站架構與 GitHub Pages 操作手冊

本文件定義「家醫科病患衛教網站（GitHub Pages 版）」的資訊架構、視覺與列印設計規範（Design System），以及如何透過 Git 與 GitHub Pages 自動化部署與更新。

---

## 1. 網站頁面階層與全站藍圖

網站採「通用版」設計（不含特定院所、醫師或 QR Code 資訊），依循 **Less is more** 原則去除冗詞，專注於**診間即時互動衛教**與**病患帶回 A4 雙面重點列印**。

### 檔案與頁面階層

```text
index.html                              —— 首頁（科別分類、頁面類型、關鍵字搜尋與狀態篩選）
├── modules/hypertension.html           —— 高血壓 (Hypertension)              [已完成]
├── modules/diabetes.html               —— 糖尿病 (Diabetes)                  [已完成]
├── modules/dyslipidemia.html           —— 高血脂 (Dyslipidemia)              [已完成]
├── modules/gout.html                   —— 高尿酸與痛風 (Gout)                [已完成]
├── modules/masld.html                  —— 脂肪肝 (MASLD)                     [已完成]
├── modules/ckd.html                    —— 慢性腎臟病 (CKD)                   [已完成]
├── modules/ckd-nutrition.html          —— 慢性腎臟病分期營養攝取建議         [已完成]
├── modules/ckd-meds-sdm.html           —— 慢性腎臟病護腎與自費藥物 SDM       [已完成]
├── modules/diabetes-nutrition.html     —— 糖尿病個人化營養建議               [已完成]
├── modules/osteoporosis-sdm.html       —— 骨質疏鬆與骨密度缺乏治療 SDM       [規劃中]
├── modules/flu-vaccine-sdm.html        —— 流感疫苗選擇 SDM 與接種注意事項    [規劃中]
└── modules/zoster-vaccine.html         —— 帶狀皰疹疫苗接種建議與注意事項     [規劃中]
```

### 主題分類架構與擴充方式（`index.html`）

- **現有科別分類**：`三高與心血管`、`內分泌與代謝`、`肝膽腸胃`、`腎臟泌尿`、`骨關節與骨鬆`、`預防保健與疫苗`。
- **頁面類型（`CONTENT_TYPES`）**：`疾病衛教`、`營養專篇`、`醫病共享決策 SDM`、`疫苗專區`。
- **搜尋能力**：同時比對中文主題名稱、英文縮寫（如 `HTN`、`DM`、`LDL`、`MASLD`、`CKD`、`SGLT2i`）、指引名稱與關鍵字（如 `722`、`S-ABCDE`、`痛風`、`finerenone`、`AST-120`）。
- **新增主題步驟**：
  1. 依 `templates/topic-template.html` 與 `SKILL.md` 對應頁面類型規範建立 `modules/<topic>.html`。
  2. 在 `index.html` 的 `TOPICS` 陣列新增一筆物件（含 `type` 與 `href: "modules/<topic>.html"`），即可自動產生分類／類型計數與搜尋索引。
  3. 若為既有疾病之延伸專題或 SDM，於對應主疾病頁面加入互連入口。
  4. 同步更新本文件下表並 `git push`。

### 全站衛教主題、實證指引與核心亮點

| 階段 | 分類 | 類型 | 主題 | 參考核心實證指引 | 核心亮點 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | 三高與心血管 | 疾病衛教 | **高血壓** | 2022 TSOC / THS 高血壓治療指引 | **S-ABCDE** 六大面向、外食減鈉、DASH 得舒飲食、規律運動 |
| Phase 2 | 內分泌與代謝 | 疾病衛教 | 糖尿病 | DAROC 糖尿病臨床照護指引 | 211 餐盤、醣類份量控制、餐後運動與體重管理 |
| Phase 2 | 三高與心血管 | 疾病衛教 | 高血脂 | 台灣血脂管理臨床路徑共識 | 減少飽和／反式脂肪、水溶性膳食纖維、減重、戒菸與有氧運動 |
| Phase 2 | 內分泌與代謝 | 疾病衛教 | 高尿酸與痛風 | 台灣痛風與高尿酸血症診治指引 | 足量飲水、戒果糖含糖飲與啤酒、高普林紅綠燈飲食、漸進減重 |
| Phase 2 | 肝膽腸胃 | 疾病衛教 | 脂肪肝 (MASLD) | TASL / 國際 MASLD 指引 | 減重 5–10%、地中海飲食、戒手搖含糖飲、有氧＋肌力訓練 |
| Phase 2 | 腎臟泌尿 | 疾病衛教 | 慢性腎臟病 (CKD) | TSN / KDIGO 腎臟病指引 | 分期調整蛋白／鈉／磷／鉀、充足飲水、避免腎毒性止痛藥與偏方 |
| **Phase 3** | 腎臟泌尿 | 營養專篇 | **慢性腎臟病分期營養攝取建議** | KDIGO 2024 / KDOQI / 國健署飲食指引 | 依期別試算每日蛋白質與熱量、禁用低鈉鹽、無機磷與川燙去鉀實戰 |
| **Phase 3** | 腎臟泌尿 | 醫病共享決策 SDM | **慢性腎臟病護腎與自費藥物 SDM** | KDIGO 2024 / FLOW / 台灣健保給付規範 | SGLT2i、Finerenone、AST-120、Semaglutide 實證效益、健保／自費差異與價值澄清 |
| **Phase 3** | 內分泌與代謝 | 營養專篇 | **糖尿病個人化營養建議** | DAROC / ADA 營養照護指引 | 211 餐盤與進食順序、熱量／醣類份數試算、隱藏澱粉辨識與台灣外食實戰 |
| 規劃中 | 骨關節與骨鬆 | 醫病共享決策 SDM | 骨質疏鬆與骨密度缺乏治療 SDM | 中華民國骨質疏鬆症學會指引 | 雙磷酸鹽、Denosumab、Romosozumab、骨鬆針劑與口服選擇 SDM |
| 規劃中 | 預防保健與疫苗 | 醫病共享決策 SDM | 流感疫苗選擇 SDM 與注意事項 | 台灣疾管署 ACIP 流感疫苗指引 | 一般四價／雞蛋培養 vs 細胞培養、佐劑加強型、高劑量抗原比較與接種後照護 |
| 規劃中 | 預防保健與疫苗 | 疫苗專區 | 帶狀皰疹疫苗接種建議與注意事項 | 台灣皮蛇防治／ACIP 成人疫苗指引 | 重組次單位疫苗 (RZV) 兩劑間隔、保護力、自費評估與常見局部反應 |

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
3. **W3C WAI / WCAG 2.1–2.2**：網頁基準字級 **`18px`**（相對 `rem` 支援 200%–400% 縮放）、行高 **`1.72`**、字距 `0.02em`、高對比色票，以及按鈕與核取方塊點擊熱區 **`≥ 44px`**。

### 診間介面互動與操作原則

- **左側固定導覽列 ＋ ScrollSpy ＋ 返回首頁**：桌面版固定於畫面左側（`width: 230px`），捲動時即時高亮目前章節，底部提供「🖨️ 列印 A4 重點單」與「← 返回衛教首頁」按鈕；窄螢幕（`<= 860px`）自動轉為頂部導覽列。
- **瀏覽器原生縮放與列印**：直接使用瀏覽器 `Ctrl + +`（或 `Ctrl + 滾輪`）縮放；點擊「🖨️ 列印 A4 重點單」直接呼叫原生 `window.print()`，無沙盒彈窗限制。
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
