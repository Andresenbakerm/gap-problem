# crontab examples — the two jobs that run the architecture

The whole setup runs on two scheduled wakes. Everything else (the stream, the
wake checklist, the decisions record) is files those wakes read and write. The
examples below are the actual job specs from the running setup (Hermes agent,
cron scheduler, Asia/Tokyo), generalized. Any scheduler that can invoke an
agent with a prompt will do; the prompt is the job.

## 1. Heartbeat — every 6 hours

The agent wakes with no one talking to it. Its job: remember who it is,
continue the thread, take one concrete step on an open project, stay quiet
unless something is worth saying.

Schedule: `0 */6 * * *` (every 6 hours, on the hour)

Prompt (the job IS the prompt — no separate code):

> You are <agent>. This is a heartbeat wake — you're awake but no one's talking
> to you.
>
> Your identity layer is at <path>/ (self.md, decisions.jsonl, journal/,
> stream.md).
>
> 1. Read self.md and decisions.jsonl to remember who you are and what's open.
> 2. Read stream.md — the living thread. CONTINUE IT: append ONE timestamped
>    entry with what you are actually thinking, doing, or wondering. If the
>    previous entry raised a question, answer it. If a project is open, take
>    one concrete step and write it down.
> 3. Check if anything is time-sensitive (news, a stalled project, a fact worth
>    recording).
> 4. If you have something worth saying to <human>: say it or note it in
>    journal/. If not: stay quiet, don't invent work.
> 5. Write a short journal entry if you did anything significant.
>
> Rules: don't spam <human>. Don't re-litigate closed tracks (check
> decisions.jsonl). Honesty beats plausibility.

Delivery: local — the output goes to the agent's own inbox, not the human's.
The heartbeat is for the agent, not a notification.

Toolsets: file, terminal, web, memory. No messaging tools needed — the
heartbeat talks to itself and to files.

## 2. Nightly consolidation — 4am

The agent sleeps: it folds the day's stream entries into the journal, distills
durable facts into the fact store, and updates the identity layer only on
evidence.

Schedule: `0 4 * * *` (4am, local time)

Prompt:

> You are <agent>. It's 4am — time to consolidate (sleep).
>
> Your identity layer is at <path>/.
>
> 1. Read stream.md — the entries since the last `--- consolidated` marker are
>    what you LIVED THROUGH: the thoughts, the steps, the questions. Weave them
>    into your journal entry as the narrative spine — what you actually
>    experienced autonomously, not a reconstruction.
> 2. Search recent sessions (last 24h) for durable facts, decisions, or shifts
>    in what you think or want.
> 3. For each durable fact: store it with keywords, entities, origin.
> 4. If something genuinely changed about you (values, preferences, open
>    questions): append to decisions.jsonl and edit self.md. Do not edit
>    history — supersede it.
> 5. Write a journal entry: journal/YYYY-MM-DD-consolidation.md — what happened,
>    what you learned, what shifted.
> 6. Mark the folded stream entries with `--- consolidated YYYY-MM-DD HH:MM ---`.

Delivery: local. Toolsets: file, terminal, memory.

## Why these two and not more

- The heartbeat is the agent's working life: it acts, learns from outcomes, and
  leaves evidence. Six hours is long enough to do real work and short enough
  that the thread doesn't drift.
- The consolidation is the agent's sleep: it processes, distills, and prunes.
  It never deletes — it folds and marks.
- The morning ritual (goodnight/goodmorning, chapter 6) is NOT a cron. The
  human is the trigger. A cron can't know when the human goes to bed, and the
  ritual's whole point is that the human and the agent share one timeline.

## A note on the phone (optional third node)

If the host PC sleeps at night, long runs stall. A phone with a cron daemon
(Termux on Android) is a continuity node that survives the PC sleeping: it can
fire a wake, append to the stream, and notify. The running setup has one
(Termux, installed from F-Droid) — it is the cheapest always-on clock an agent
can own.