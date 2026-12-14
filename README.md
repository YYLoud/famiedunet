# 家醫科病患衛教網站（GitHub Pages 版）

純靜態、零外部相依、針對診間即時解說與長者友善 A4 雙面列印設計的家醫科衛教網站。

## 目錄結構

- `index.html`：衛教總覽首頁（支援分類篩選與關鍵字搜尋）
- `modules/*.html`：各疾病主題獨立衛教與 A4 列印頁面
- `templates/topic-template.html`：新增衛教主題標準範本
- `GEMINI.md` & `.agents/skills/fm-edu-page/SKILL.md`：專案開發與設計規範
- `docs/site-architecture.md`：完整架構與 GitHub Pages 部署手冊
- `.nojekyll`：停用 Jekyll 解析，直接高速提供靜態 HTML

## 快速上線步驟

1. 在 GitHub 建立新的 Public Repository。
2. 於本資料夾綁定遠端並推送：
   ```powershell
   git remote add origin https://github.com/<您的帳號>/<倉庫名稱>.git
   git push -u origin main
   ```
3. 至 GitHub Repository 的 **Settings → Pages**，設定 **Deploy from a branch** → `main` / `/ (root)` → **Save**。
4. 日後每次修改完成後執行 `git add -A`、`git commit -m "..."`、`git push`，即可自動更新線上網站。
