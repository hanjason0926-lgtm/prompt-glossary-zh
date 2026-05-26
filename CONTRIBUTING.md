# 貢獻指南

感謝你願意讓這本辭典變更好。本 repo 的核心價值是「**查得到、抄得走、貼上就能用**」,所以貢獻前請先確認你的 PR 維持這個調性。

## 我可以貢獻什麼?

| 類型 | 範例 | Issue 標籤 |
|---|---|---|
| 新增關鍵字 | 補一個 docs/ 還沒收錄的中文 prompt 關鍵字 | `new-keyword` |
| 改進範例 | 改寫某個關鍵字的 before/after 讓它更貼近實戰 | `improve-example` |
| 新增模板 | 新增 templates/ 下的可複製模板 | `new-template` |
| 新增案例 | 新增 examples/ 下的真實 before/after | `new-example` |
| 修正錯誤 | 錯字、連結失效、格式跑掉 | `fix` |
| 翻譯/簡轉繁 | 維持全 repo 繁體中文一致性 | `i18n` |

## 新增關鍵字的 PR 規範

**必須遵守統一 schema**,否則辭典型體驗會破功。新增關鍵字請按以下格式塞進對應的 `docs/0X-XXX.md` 章節:

```markdown
### N. 關鍵字名

| 欄位 | 內容 |
|---|---|
| **定義** | 一句話說明這個關鍵字在控制 AI 做什麼 |
| **何時用** | 2-3 個典型情境 |
| **常配** | 與哪些關鍵字常一起用(請 cross-link 到對應章節) |

**Prompt 範例**:

\`\`\`text
請把 ...(可直接複製貼上的中文 prompt)
\`\`\`

**Before / After**:

- ❌ Before:模糊的問法
- ✅ After:用關鍵字改寫後的問法
```

### 五個原則

1. **繁體中文**:不接受簡體,簡體 PR 會被請求改成繁體再合併。
2. **可複製貼上**:prompt 範例必須是完整可用的句子,不要只寫片段。
3. **貼近職場**:before/after 請用台灣 IT/職場/上班族情境,不要用太理論的學術例子。
4. **不要散文化**:辭典就是辭典,請維持 schema 表格化,不要寫成部落格文章。
5. **cross-link**:「常配」欄位請用 markdown 連結指到其他章節的對應關鍵字。

## PR Template

開 PR 時請複製以下範本到 PR 描述:

```markdown
## 類型
- [ ] 新增關鍵字
- [ ] 改進範例
- [ ] 新增模板
- [ ] 新增案例
- [ ] 修正錯誤
- [ ] 其他

## 變更摘要
(一句話說明這個 PR 做了什麼)

## 影響檔案
- docs/0X-XXX.md
- templates/XXX.md

## Checklist
- [ ] 全繁體中文
- [ ] 遵守關鍵字 schema(若為新增關鍵字)
- [ ] prompt 範例可直接複製貼上使用
- [ ] before/after 是台灣職場情境
- [ ] 「常配」欄位有 cross-link
- [ ] README 的 20 個必記關鍵字表是否要更新? (若為高頻關鍵字)
```

## Issue 標籤分類

- `new-keyword` ── 想新增關鍵字但還沒寫好,可開 issue 討論
- `improve-example` ── 覺得現有 before/after 不夠好
- `fix` ── 錯字、連結、格式問題
- `discussion` ── 純討論,例如「OO 關鍵字該歸在 02 還是 03?」
- `good-first-issue` ── 適合新手練手的小任務

## 開發環境

本 repo 純 markdown,不需要任何工具。建議:

- 編輯器:VS Code / Typora / 任意支援 markdown preview 的工具
- 校稿:用 AI 助理本身來檢查 prompt 範例是否真的可用(吃自己的狗糧)

## 行為準則

請保持友善與專業。本 repo 不接受人身攻擊、政治論戰、廣告等與 prompt 工程無關的內容。
