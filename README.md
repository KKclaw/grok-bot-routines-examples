# grok-bot-routines-examples

English first, 繁體中文在後 (Traditional Chinese follows below).

## English

Four example routine write-ups for Grok Bot and similar agent platforms, plus a list of anti-patterns. Each example gives a trigger or schedule, a prompt you can adapt, the result you should expect, and what has not been tested.

### Status: read this first

- **Everything here is example text and has not been tested.** There are no exported routine configuration files in this repository, and no claim of saved usage or cost.
- The rules come from the official Grok Bot guides (as I read them) and from my own setup. Guides and platform features change. Check the current official guides before relying on any rule.
- This is not an official xAI project.

### Contents

| File | Idea |
|---|---|
| `routines/event-over-polling.md` | React to an event instead of checking on a timer |
| `routines/watch-until-done.md` | A watcher that only runs while a job is being watched |
| `routines/weekly-x-bookmarks-digest.md` | A weekly, read-only digest of X bookmarks |
| `routines/quiet-when-nothing-new.md` | End the run silently when nothing changed |
| `anti-patterns.md` | Habits that waste usage or create noise |

### How to use

Copy a prompt, replace every `<placeholder>` with your own value, create the routine disabled, run it once by hand, and enable it only if the result looks right. Keep anything that sends, posts, or pays as a draft until you approve it.

### Related

The `watch-until-done`, `x-bookmarks-digest`, and `bot-routine-defaults` skills in the sibling repository `grok-agent-skills` contain the longer procedures that these examples refer to.

### Privacy

All names, channels, addresses, and identifiers in the examples are placeholders in angle brackets. Do not put real keys, tokens, or personal data into a routine prompt.

### License

| Files | License |
|---|---|
| Everything in this repository (all documents) | CC BY 4.0, see `LICENSE-docs` |
| Code | There is no code yet. If code is added, it is MIT, see `LICENSE` |

Copyright 2026 KKclaw.

## 繁體中文

四份適用於 Grok Bot 及類似代理平台的 routine 範例文件，另附一份反模式清單。每份範例都提供觸發條件或排程、可自行調整的提示詞、應預期的結果，以及尚未測試的部分。

### 狀態：請先閱讀

- **這裡的所有內容皆為範例文字，且尚未經過測試。**本儲存庫中沒有任何匯出的 routine 設定檔，也未聲稱節省任何用量或費用。
- 這些規則來自官方 Grok Bot 指南（依我的閱讀理解）以及我個人的設定。指南與平台功能會變動。在依賴任何規則之前，請先查閱目前的官方指南。
- 這不是 xAI 的官方專案。

### 目錄

| 檔案 | 概念 |
|---|---|
| `routines/event-over-polling.md` | 對事件做出反應，而非以計時器定期檢查 |
| `routines/watch-until-done.md` | 只在任務被監看期間才運作的監看器 |
| `routines/weekly-x-bookmarks-digest.md` | 每週一次、唯讀的 X 書籤摘要 |
| `routines/quiet-when-nothing-new.md` | 沒有任何變化時，安靜地結束本次執行 |
| `anti-patterns.md` | 浪費用量或製造噪音的習慣 |

### 使用方式

複製一段提示詞，把每個 `<placeholder>` 換成你自己的值，以停用狀態建立 routine，先手動執行一次，只有在結果看起來正確時才啟用它。任何會送出、張貼或付費的內容，在你核准之前都保持為草稿。

### 相關資源

姊妹儲存庫 `grok-agent-skills` 中的 `watch-until-done`、`x-bookmarks-digest` 與 `bot-routine-defaults` 技能，收錄了這些範例所參考的、篇幅更長的操作程序。

### 隱私

範例中所有的名稱、頻道、位址與識別碼，都是以角括號標示的佔位符。請勿將真實的金鑰、權杖或個人資料放入 routine 的提示詞中。

### 授權

| 檔案 | 授權 |
|---|---|
| 本儲存庫中的所有內容（所有文件） | CC BY 4.0，請參閱 `LICENSE-docs` |
| 程式碼 | 目前尚無程式碼。若日後加入程式碼，則採用 MIT 授權，請參閱 `LICENSE` |

Copyright 2026 KKclaw.
