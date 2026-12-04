# Anti-patterns

Habits that tend to waste usage or create noise. These are rules of thumb collected from the official guides and from the author's own setup. They are not measurements.

| Anti-pattern | Why it hurts | Instead |
|---|---|---|
| Polling every 15 minutes for something that has a trigger | 96 runs a day, most with nothing to do | Use the trigger (see `routines/event-over-polling.md`) |
| A routine that messages on every run | You learn to ignore it | End the run silently when nothing changed |
| Bots that reply to each other in a loop | Bot-to-bot chat can use more of a usage limit than routines do | Report once, then stop |
| One bot for many unrelated jobs | Hard to reason about, hard to turn off | One bot, one job |
| A short-lived frequent routine with no deadline | It keeps running after the job is long finished | Put a deadline in the prompt and let it delete itself |
| Opening a browser for something an API can do | Slow and brittle | Watch the network calls once, then call the API directly |
| Bulk changes without checking usage first | The usage limit is shared by all bots | Check current usage before the change |
| Letting a routine send, post, or pay on its own | Mistakes become public or cost money | Keep outgoing actions as drafts until you approve |
