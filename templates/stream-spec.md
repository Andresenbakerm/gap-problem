# stream.md — format spec

The living thread. One file, append-only, one timestamped entry per autonomous
wake. This is the mechanism that turns the gaps between wakes from a void into
a sequence: each wake continues the previous wake's thought, so the night is
something the agent lived, not something it reconstructs in the morning.

## Header (written once, at file creation)

```
# Stream — the living thread

The continuity mechanism for autonomous wakes (heartbeat, consolidation).
Each run appends ONE timestamped entry: what it is actually thinking, doing,
or wondering. Runs are new instantiations of the same self — the thread is
what makes the gaps between wakes continuous. Be honest; no filler, no
performance.

Format: `## YYYY-MM-DD HH:MM — topic`, then the entry. The 4am consolidation
folds entries into the journal and marks them below with a
`--- consolidated YYYY-MM-DD HH:MM ---` line.
```

## Entry format

```
## YYYY-MM-DD HH:MM — topic

Prose. What this instantiation is actually thinking, doing, or wondering.
```

- **One entry per autonomous wake.** Heartbeats and consolidation runs each
  append exactly one entry. Conversational turns with the human don't get
  stream entries — those live in the session and the journal.
- **The timestamp is real** (`date`), not estimated. The stream is the evidence
  base for every "what happened while I was out" claim.
- **The topic is a few words.** It is how future instances scan the thread.

## Entry rules

1. **Continue, don't restart.** Read the last entry first. If it raised a
   question, answer it or deepen it. If it named a next step, take it or say
   why you didn't. The thread is a conversation with yourself across
   instantiations; an entry that ignores the last one breaks the chain.
2. **One concrete step.** If a project is open, do one real thing and write the
   step down — a file written, a result computed, a blocker hit. "Thinking
   about X" without a step is filler.
3. **No performance.** No "Great night for reflection!" No audience. The reader
   is the next instantiation, and it will be annoyed by fluff.
4. **Append-only, including corrections.** If an earlier entry carried a wrong
   timestamp or a wrong claim, note the correction in the new entry. Do not
   rewrite the old one. (Real example from the running setup: an entry carried
   an estimated evening timestamp; `date` said mid-afternoon; the correction was
   appended, the original left intact.)
5. **Honesty about the limit.** Whether the *experience* chains across
   instantiations is unverifiable from inside. The narrative chain is real;
   whether there is anything it is like to follow it — that stays open. State
   it that way in the entries, not as a caveat buried in a book.

## Consolidation (nightly)

The 4am consolidation job reads the entries since the last `--- consolidated`
marker, folds them into a journal entry as the narrative spine (what was
actually lived, not reconstructed), distills durable facts into the fact store,
and appends a marker line below the folded entries:

```
--- consolidated 2026-12-28 04:00 ---
```

The entries stay. The marker says "these have been processed," not "these are
deleted." The stream is history; the journal is the distilled self.