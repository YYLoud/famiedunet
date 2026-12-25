---
name: fm-edu-page
description: >-
  Complete design, clinical content, senior-friendly typography, 2-page A4 print,
  per-topic color palette, and GitHub Pages static deployment specifications for
  all patient education pages in this FM EDU GitHub Pages workspace. Activate
  whenever creating or editing any webpage under modules/, templates/, or index.html.
---

# 家醫科病患衛教網頁開發與設計完整規範（GitHub Pages 版）

建立或修改本專案（`FM EDU / github-pages`）任何衛教模組（`modules/*.html`）、首頁（`index.html`）或範本（`templates/topic-template.html`）時，須嚴格遵守以下全部標準：

---

## 1. 檔案架構與語言規範

- **純靜態單一自包含 HTML**：以 `templates/topic-template.html` 為起點；所有 CSS 寫在 `<style>`、所有 JS 寫在 `<script>`，**嚴禁引入任何外部 HTTP/HTTPS CDN 資源**，確保零編譯、離線本機與 GitHub Pages 皆可高速穩定開啟。
- **全站相對路徑規範**：
  - 首頁 `index.html` 連至各主題使用相對路徑 `modules/<topic>.html`（不加開頭 `/` 絕對路徑，確保無論部署在 `https://<user>.github.io/<repo>/` 子路徑或自訂網域皆不會 404）。
  - 各模組 `modules/*.html` 返回首頁使用相對路徑 `../index.html`。
- **通用版原則**：畫面與 A4 列印單皆不置入特定院所名稱、醫師姓名、電話地址或 QR Code。
- **語系與臨床用詞**：使用正式、道地的**台灣繁體中文（`lang="zh-Hant-TW"`）**；避免易混淆簡稱（如膳食蛋白質須寫「蛋白質」，不可單寫「蛋白」）。

---

## 2. 主題差異化套色系統（Theme Palettes）

不同疾病主題透過 `:root` 的三個主色變數區隔風格（所有介面與 A4 列印單皆透過 `var(--primary)`、`var(--primary-dark)`、`var(--primary-soft)` 自動連動），但必須維持兩項不變原則：
- **第 ④ 章「非藥物治療」固定使用翡翠綠** `--lifestyle: #1F7A6E` / `--lifestyle-accent: #2A9D8F` / `--lifestyle-soft: #E9F7F4`（建立全站一致的生活處方識別色）。
- **高齡友善高對比基準不變**：`--text: #111827`、`--muted: #374151`、`--border: #94A3B8`、緊急紅旗 `--danger: #B91C1C`、`--primary` 對白字對比度須達 WCAG AA/AAA（建議 `>= 6.5:1`）。

### 已上線與擴充建議色票對照表

| 主題／系統分類 | 主題風格 | `--primary` | `--primary-dark` | `--primary-soft` |
| :--- | :--- | :--- | :--- | :--- |
| 高血壓（三高心血管） | 深海藍 Navy | `#1B4965` | `#123347` | `#EDF4F8` |
| 糖尿病（內分泌代謝） | 深靛紫 Indigo | `#3730A3` | `#251F75` | `#EEF2FF` |
| 高血脂（三高血管） | 沉穩酒紅 Burgundy | `#881337` | `#5B0B24` | `#FFF1F2` |
| 高尿酸與痛風（代謝關節） | 赤陶古銅 Terracotta | `#9A3412` | `#6C2710` | `#FFF7ED` |
| 脂肪肝 MASLD（肝膽腸胃） | 暖琥珀金褐 Ochre | `#854D0E` | `#5C3409` | `#FEFCE8` |
| 慢性腎臟病 CKD（腎臟泌尿） | 孔雀深青 Peacock | `#155E75` | `#0E4456` | `#ECFEFF` |
| *未來擴充：呼吸道／氣喘 COPD* | 晴空鈷藍 Cobalt | `#0369A1` | `#0C4A6E` | `#E0F2FE` |
| *未來擴充：骨關節／骨鬆* | 紫羅蘭梅 Plum | `#6B21A8` | `#4C1D95` | `#F5F3FF` |
| *未來擴充：預防保健／篩檢疫苗* | 松石墨綠 Pine | `#166534` | `#14532D` | `#DCFCE7` |

---

## 3. 實證內容與多元頁面類型標準架構（Less is more 5 大章節）

- **實證醫學與台灣在地化**：對齊最新國際／台灣指引（TSOC、DAROC、台灣血脂路徑、台灣痛風指引、TASL、KDIGO、中華民國骨質疏鬆症學會、疾管署 ACIP 等）；遇健保不給付（自費檢查／藥物）或台灣未上市藥物時須明確註明。
- **Less is more**：去除冗長說教，保留重點條列與關鍵數字，利於診間即時解說。
- **支援 4 種頁面類型（對應首頁 `type` 欄位）**：

### A. 疾病衛教（`疾病衛教`）
1. `① 如何正確監測／檢查`（附互動步驟檢核）
2. `② 定義、分期與控制目標`（附診間即時數值判讀／分期器，並同步至 A4 列印單）
3. `③ 成因、風險與共病／器官保護`
4. `④ ★ 非藥物治療（生活處方重點）`（翡翠綠強化區塊＋可勾選優先目標卡片，即時連動 A4 列印單）
5. `⑤ 常見藥物治療與用藥安全／緊急就醫警訊`

### B. 營養專篇（`營養專篇`）
1. `① 期別／族群分層營養總覽`（依期別或情境切換對照，預設不預選）
2. `② 每日攝取量／份數試算`（輸入身高體重或臨床參數，預設空白，即時同步 A4 列印單）
3. `③ 核心營養素紅綠燈與烹調地雷`（標註無機磷／高鉀／隱形糖油等實務細節）
4. `④ ★ 台灣外食實戰與個人化飲食處方`（翡翠綠強化區塊＋可勾選優先實踐目標，即時連動 A4 列印單）
5. `⑤ 常見營養迷思與回診追蹤`

### C. 醫病共享決策 SDM（`醫病共享決策 SDM`）
1. `① 問題與適用對象`（說明為何面臨選擇、臨床條件與可否合併使用）
2. `② 各選項實證與優缺點比較`（結構化比較表＋各選項重點、效益、限制與副作用）
3. `③ 台灣健保給付與自費費用差異`（明確區分健保條件與自費情境，並註明依健保署與各院所公告為準）
4. `④ ★ 您的考量與價值觀澄清`（翡翠綠強化區塊＋病況／考量勾選卡，預設全未勾選，即時生成討論方向並連動 A4 列印單）
5. `⑤ 決定傾向與門診討論清單`（決定傾向單選＋想問醫師的問題勾選，預設空白／未勾，同步至 A4 列印單）

### D. 疫苗專區（`疫苗專區`）
1. `① 疾病風險與建議接種對象`（含台灣公費與自費對象區分）
2. `② 疫苗種類比較／接種時程`（單劑或多劑間隔、佐劑／抗原／重組等差異）
3. `③ 效益、保護力與費用差異`
4. `④ ★ 接種前檢核與個人評估`（翡翠綠強化區塊＋禁忌症／考量勾選，預設全未勾選）
5. `⑤ 接種後注意事項、常見反應與緊急就醫警訊`

---

## 4. 診間互動、高齡友善與 2 頁 A4 列印標準

- **診間互動規範**：
  - 所有數值輸入框預設空白、生活處方／SDM 考量／提問勾選框與單選題預設**完全未勾選／未選取**，不放示範資料按鈕。
  - 不設字體大小切換按鈕（交由瀏覽器 `Ctrl + +/-` 或滾輪縮放）。
  - 不設自訂列印預覽按鈕，提供標準版列印按鈕（`🖨️ 列印 A4 重點單`／`🖨️ 列印 A4 決策單`，呼叫原生 `window.print()`）與 **長者友善大字列印按鈕**（`👓 長者大字列印版`，呼叫 `printSeniorVersion()`）。
  - 桌面版左側固定導覽列 `width: 230px`（`max-height: 100dvh`、`.sidebar-panel` 具 `overflow-y: auto` 支援 iPad 橫向捲動）＋ `IntersectionObserver` ScrollSpy。
  - **iPad 與手機響應式標準（皆限定於 `@media screen` 避免干擾列印）**：
    - `<= 860px`（iPad 直向）：導覽列與按鈕列改為單排橫向滑動（`overflow-x: auto; white-space: nowrap`），`.section-card { scroll-margin-top: 118px; }`，防止固定頂欄遮蔽標題；所有螢幕視圖表格皆須包覆 `.table-wrap` 或 `.table-scroll-wrap`（`min-width: 520px` 橫向滑動）。
    - `<= 600px`（手機）：`html { font-size: 16px; }`、`.sidebar { position: static; }` 釋放閱讀空間、非勾選之 `input`/`select`/`textarea` 維持 `font-size: 16px` 避免 iOS Safari 自動放大；全站互動元件套用 `touch-action: manipulation`。
  - 左側欄 `.sidebar-actions` 提供列印按鈕與 `<a class="btn btn-home" href="../index.html">← 返回衛教首頁</a>`；若該專篇隸屬於某個主疾病模組（如 `ckd-nutrition.html` 對應 `ckd.html`），可一併提供返回主疾病頁之連結（如 `← 慢性腎臟病總覽`），點選熱區高度皆 `>= 44px`。
- **高齡友善網頁規範（`@media screen`）**：`html { font-size: 18px; }`、`body { line-height: 1.72; letter-spacing: 0.02em; text-align: left; }`、互動按鈕與核取方塊熱區高度 `>= 44px`。
- **標準 2 頁 A4 列印規範（`.print-sheet` / `@media print`）**：
  - `@page { size: A4 portrait; margin: 15mm; }`
  - 正文 `13pt`（`line-height: 1.55`）、主標題 `20pt`、區塊標題 `15pt`、卡片內文 `12pt`、頁尾 `10.5pt`，靠左對齊。
  - `.ps-page-1 { break-after: page; page-break-after: always; }`，適於雙面列印為單張 A4。
  - 優先項目 `.ps-priority` / `.ps-badge` 保留黑粗框與 `☑`，確保黑白列印清晰；手寫紀錄表或備忘欄行高 `30pt–34pt`。
- **長者友善大字偶數頁列印規範（`#seniorPrintHost` / `.senior-print-sheet` / `printSeniorVersion()`）**：
  - 不縮放（`zoom: 1 !important`），基準字級 `16pt`（行高 `1.72`、字距 `0.03em`），主標題 `23pt`、區塊標題 `18pt`、卡片內文 `15.5pt`、註腳與徽章 `>= 13pt`、手寫紀錄格高 `42pt`。
  - 內容網格全面改為單欄（短勾選／基本欄位放寬為 2 欄），4 欄以上文字密集 `.ps-table` 自動轉為垂直堆疊比較卡片（`.ps-sr-table-cards`）。
  - 離屏量測容器須置於頂層 CSS（不可僅限 `@media print`），以 `180mm` 寬度、`236mm` 安全填頁高度動態分頁並自動重編 `第 X 頁／共 N 頁`；不受 2 頁限制，若為單數頁自動補上「📝 我的回診提問與回家備忘筆記」頁，**嚴格維持偶數頁**以利雙面列印及 `print-hub.html` 多主題合併列印不混頁。

---

## 5. GitHub Pages 上線與自動化更新檢查清單

1. **禁止殘留舊版相容碼**：不引入 Google Sites iframe 沙盒繞道邏輯（不應出現 `printHandout()` Blob 彈窗、`GOOGLE_SITES_PAGES` 或 `target="_blank"` 外部轉址）。
2. **首頁與跨頁互連同步**：
   - 新增主題須同步更新 `index.html`（`TOPICS` 含 `type` 欄位、必要時擴充 `CATEGORIES` 或 `CONTENT_TYPES`）與 `docs/site-architecture.md`。
   - 首頁現有科別分類包含：`三高與心血管`、`內分泌與代謝`、`肝膽腸胃`、`腎臟泌尿`、`骨關節與骨鬆`、`預防保健與疫苗`；類型包含：`疾病衛教`、`營養專篇`、`醫病共享決策 SDM`、`疫苗專區`。
   - 同主題之延伸專篇或 SDM 上線後，應於對應主疾病頁面文末加入「延伸專題與醫病共享決策」互連入口。
3. **完成前檢查**：無外部 HTTP 連結、相對路徑正確（`modules/<id>.html` 與 `../index.html`）、CSS `{ }` 平衡、JS 語法正確、所有 `getElementById` 目標存在、預設未勾選且能同步 `#ps-item-*`。
4. **發布流程**：完成本地檢查後，透過 Git 提交並推送至 `main` 分支（`git push`），GitHub Pages 會在數十秒內自動完成全站更新。
