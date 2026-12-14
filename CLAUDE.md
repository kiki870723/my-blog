# 部落格維護規則（給 AI 看的 LLM Wiki 規則）

這是一個 Quartz 5 部落格。`content/` 是 Obsidian vault，也是網站內容。

## 分工
- **作者**只寫 `content/posts/` 的文章。不要改作者文章的正文；只可以補 frontmatter 的 `tags`、`description`，以及在文末加 `[[連結]]`。
- **AI** 維護 `content/wiki/`（概念頁）、`content/wiki/index.md`（概念目錄）和 `content/tags/`（標籤說明頁）。

## 「整理 wiki」時要做的事
1. 找出新增或修改過的 `posts/` 文章（`git status`、`git log`）。
2. 讀每篇文章，找出值得獨立成頁的概念（人物、工具、方法、主題）。
3. 概念頁已存在就更新，不存在就新增 `content/wiki/<概念名>.md`，格式：
   - frontmatter：`title`、`tags`、`aliases`（同義詞）、`description`
   - 一段簡短定義，然後 `## 相關文章`（`[[posts/...]]`）與 `## 相關概念`（`[[wiki/...]]`）
4. 更新 `content/wiki/index.md` 的概念目錄。
5. 統一標籤用詞：沿用已有標籤，不要造近義的新標籤。
6. 把這次做了什麼寫進 `content/wiki/log.md`（日期、文章、新增/更新的概念頁）。

## 規則
- 連結一律用 Obsidian wikilink `[[路徑|顯示文字]]`。
- `content/private/` 和 `content/templates/` 不會發布，不要連到它們。
- 改完先跑 `npx quartz build` 確認沒有錯誤。
