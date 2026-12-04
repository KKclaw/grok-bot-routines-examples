# Event over polling

**Status: example text, not tested.**

## When to use it
You need to react when something happens: a pull request is opened, a message arrives, an invoice is paid, a build fails.

## Instead of
A routine that wakes on a timer and looks. A routine that runs every 15 minutes runs 96 times a day, and most runs find nothing (this arithmetic is quoted in the official Grok Bot guides; check the current guides for details).

## Setup
- Trigger: the event source your platform supports, for example a webhook, a chat message in `<channel>`, or a mail to the bot's inbox.
- Schedule: none.

## Prompt
```
When <event> happens in <source>:
1. Read only the item that triggered this run.
2. Decide whether it needs action using these rules: <rules>.
3. If it needs action, prepare a draft reply or a short summary and send it to me for approval. Do not send anything outside this chat yourself.
4. If it does not need action, do nothing and say nothing.
```

## Expected result
One run per real event, and no output for events that do not matter.

## Not tested
Which triggers your plan offers, how many runs this saves in your account, and the exact wording your platform needs for a trigger.
