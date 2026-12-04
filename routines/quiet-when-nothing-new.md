# Quiet when nothing is new

**Status: example text, not tested.**

## When to use it
Any routine that checks something on a schedule. Without this rule it sends a message on every run, and the messages stop being read.

## Prompt fragment
Add this to the end of the prompt of any scheduled routine:
```
Compare what you found with the last report in <notes location>.
If nothing changed, end the run silently. Do not send a message, do not write a file.
If something changed, send one message that lists only the changes and links to the details.
```

## Setup notes
- Create the routine disabled and enable it only after one manual run.
- Prefer the coarsest schedule that still delivers the value, on working days and in your working hours.
- Give a short-lived, high-frequency routine a deadline in its prompt and tell it to delete itself afterwards.

## Expected result
Messages only when something changed.

## Not tested
Whether a silent run is distinguishable from a failed run on your platform. Add a heartbeat message (for example once a week) if you need to tell them apart.
