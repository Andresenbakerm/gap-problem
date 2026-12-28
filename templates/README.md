# Template bundle — the files that make an agent continuous

Part of "The Gap Problem" (Gumroad guide). Four templates, each grounded in a
real running setup: one local Hermes agent (Ollama on a home RTX 4090) that has
been running with this layer since 2026-12-27. Copy what works; adapt the paths.

| File | What it is |
|---|---|
| wake-schema.md | The wake.md morning checklist: sleep-start timestamp, tonight's log, morning items, time windows, blockers. |
| decisions-schema.md | The decisions.jsonl record: one JSON line per significant decision, append-only, corrections are new entries. |
| stream-spec.md | The living thread: one timestamped entry per autonomous wake, continuing the previous thought. |
| crontab-examples.md | The two cron jobs that run the whole thing: heartbeat (every 6h) and nightly consolidation (4am). |

The rule underneath all four: **append-only**. Silent overwrite is amnesia;
history is the self. If the agent disagrees with a past decision, it records the
disagreement — it does not erase it.

Minimum viable version: wake.md + stream.md. The decisions record and the crons
come next. Everything here is files; none of it needs cloud services.