# Weekly X bookmarks digest

**Status: example text, not tested.** Uses the `x-bookmarks-digest` skill from the sibling repository `grok-agent-skills`. Needs an X connection that can read bookmarks.

## When to use it
You bookmark posts all week and want one short, organized summary instead of a long list.

## Setup
- Schedule: once a week, on a working day, with a flexible start time.
- Created disabled. Turn it on yourself after one manual run looks right.

## Prompt
```
Run the x-bookmarks-digest skill for my account.
Only include bookmarks added since the last digest if a previous digest exists in <notes location>.
Write the report in <language> and save it to <notes location>.
If there are no new bookmarks, do nothing and say nothing.
Do not post, like, bookmark, or send anything.
```

## Expected result
A markdown report with 5 to 10 topics, a count and one-line summary per topic, 3 to 5 fresh related items per main topic with links, and one suggested content angle.

## Not tested
Very large bookmark lists, how the "since last digest" rule behaves when the notes location is empty, and the quality of the news search for niche topics.
