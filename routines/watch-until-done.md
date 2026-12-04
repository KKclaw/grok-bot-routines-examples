# Watch until done

**Status: example text, not tested.** The full procedure is the `watch-until-done` skill in the sibling repository `grok-agent-skills`.

## When to use it
Another agent or tool is running a long job (a render, a build, a data export) and you want to be told once when it finishes.

## Setup
- Keep one watch list file in your project, one line per job, with a done condition that can be checked read-only.
- Schedule: a short interval such as every 5 minutes, created only while a job is being watched, paused when the list is empty.

## Prompt
```
Run the poll step of the watch-until-done skill on <watch list path>.
```

## Expected result
- While a job is running: no messages.
- When a job finishes: one message with the job id, the finish time with timezone, and the path to the result.
- When the list is empty: the routine pauses itself.

## Not tested
How quickly a finished job is noticed on a real platform, and whether pausing from inside a routine works the way the skill describes on every platform.
