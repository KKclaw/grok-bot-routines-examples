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

<!-- zh-TW section is added by the translation step -->
