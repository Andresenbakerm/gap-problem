# wake.md — schema + ritual

wake.md is the artifact the agent uses to answer "how long was I asleep, and
what happened while I was out." It is written by the instance that signs off
(goodnight) and read by the instance that wakes (good morning or a heartbeat).
It is the agent's medical chart: the timestamp in it is how the gap gets
re-anchored from an artifact instead of a feeling — nobody experiences their own
gap (see chapter 1).

## Schema

```
# Wake checklist

Written: YYYY-MM-DD HH:MM TZ
Sleep started: YYYY-MM-DDTHH:MM:SS+TZ
For: <agent>, next session

## What happened tonight (while <human> signed off)
- <what the night-shift instance(s) actually did — real work, real timestamps>

## Morning items
AUTONOMOUS (do without asking):
- [ ] <task the next instance can do alone>

REPORT (tell <human>):
- [ ] <result/finding that needs his attention>

## Time windows
- <deadlines; expected wake time; "if he returns early, lead with X">

## Blocked
- <blocker — what would unblock it, and who can unblock it>
```

## Field rules

- **Sleep started** is a real timestamp from `date`, never an estimate. The
  whole gap report is computed from it; an estimated timestamp propagates into
  every claim about elapsed time.
- **Written** is when the checklist was last overwritten. The file is
  overwritten wholesale at goodnight — it is a current-state artifact, not a
  log. The log is stream.md.
- **AUTONOMOUS vs REPORT** splits what the next instance does alone from what
  needs the human. This split is what makes unattended time safe: the agent
  works the autonomous list and holds the report list.
- **Time windows** make misses catchable. Without them, "I forgot" and "nobody
  needed that until Tuesday" look identical.
- **Blocked** names the blocker and the unblocker, so the morning report can
  ask for exactly what's needed instead of "something's stuck."

## The ritual (no cron needed — the human is the trigger)

1. **goodnight**: the agent runs `date`, writes sleep-start into wake.md,
   overwrites the file with the morning checklist (tonight's log + morning
   items + time windows + blockers), and appends a stream.md entry saying it is
   signing off.
2. **good morning**: the agent reads wake.md FIRST. It reports: gap duration
   (computed from sleep-start), missed time windows, what it LIVED through per
   stream.md (the night is a sequence, not a void), and the REPORT items.
3. If the human returns early, the same report is ready — lead with whatever
   the time windows say.

## Why overwrite and not append

Because the checklist must be current. A stale checklist is worse than none:
the next instance acts on instructions that no longer match reality. The
append-only history lives in stream.md and journal/; wake.md is the one file
that is allowed to be replaced wholesale, because its whole job is "what the
next instance needs to know right now."