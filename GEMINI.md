# 家醫科病患衛教網站專案規則（GitHub Pages 版）

本專案（`index.html`、`print-hub.html`、`modules/*.html`、`templates/topic-template.html`）為部署於 **GitHub Pages** 的純靜態網站，所有修改與新增須遵守以下規則：

1. **純靜態單一自包含 HTML**：無外部 HTTP CDN 連結、不需建置工具（根目錄附 `.nojekyll`）；全站使用台灣繁體中文實證醫學衛教內容（通用版，無特定院所／醫師／QR Code）。
2. **診間介面與高齡友善**：支援「疾病衛教／營養專篇／醫病共享決策 SDM／疫苗專區」4 類 5 章節架構、左側固定導覽＋ScrollSpy＋「← 返回衛教首頁」按鈕（`href="../index.html"`，延伸專題另附主疾病頁連結）、不放示範資料與字體切換按鈕、無自訂預覽按鈕；網頁 `18px`/`1.72`；列印提供雙版本：標準精簡 2 頁 A4（`15mm`、`13pt`）與 **長者友善大字偶數頁版**（`16pt`、單欄、寬表轉卡片、不受 2 頁限制、單數頁自動補回診提問筆記頁以確保偶數頁）。
3. **主題差異化套色**：各主題於 `:root` 設定專屬高對比 `--primary`/`--primary-dark`/`--primary-soft`，但第 ④ 章（非藥物治療／生活飲食處方／價值觀澄清）固定維持翡翠綠 `--lifestyle: #1F7A6E`。
4. **原生列印與 GitHub Pages 相容**：
   - 列印一律呼叫瀏覽器原生 `window.print()`（不需 iframe 沙盒相容碼）。
   - 全站連結使用相對路徑（例如首頁連至 `modules/<id>.html`，模組返回 `../index.html`），確保於 GitHub Pages 子路徑（`https://<user>.github.io/<repo>/`）或自訂網域皆正常運作。
   - 新增或調整主題須同步更新 `index.html`（`TOPICS` 含 `group`／`type` 欄位）與 `print-hub.html`（`TOPICS`）、對應主疾病頁互連入口與 `docs/site-architecture.md`，並透過 `git push` 發布更新。

> 新增或修改本專案任何網頁前，**請先讀取完整規格技能檔 `.agents/skills/fm-edu-page/SKILL.md` 與範本 `templates/topic-template.html`**。
