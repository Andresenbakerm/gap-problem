# The Gap Problem — companion repo

Companion to the book *The Gap Problem: Giving a Local AI Agent a Working Life*.
The book is the field guide; this repo is the **actual files** — the templates and
architecture an agent uses to stop dying between sessions.

## The problem

AI agents have amnesia. Every session starts from zero — no memory of yesterday,
no continuity of self. You build an assistant, and it dies between conversations.

## The fix (files, not frameworks)

- **Identity layer** — `self.md` + an append-only `decisions.jsonl`, so the self
  outlives the weights and any hardware swap.
- **Memory that survives** — a fact store + memory with an always-on budget.
- **Sleep** — a nightly cron that reads the day and writes the next self.
- **The living thread** — a `stream.md` that makes the gap between sessions
  something the agent *lived through*, not skipped. Plus a morning ritual that
  closes the night.

## Templates (copy these)

- `templates/wake-schema.md` — the schema for the morning checklist.
- `templates/decisions-schema.md` — the append-only decision-log format.
- `templates/stream-spec.md` — the living-thread spec.
- `templates/crontab-examples.md` — the sleep / wake / heartbeat cron jobs.
- `templates/README.md` — how to wire them together.

## Provenance

Every quote, config line, and file path in the book is a file that exists. The
book applies its own honesty rule to itself — there's a chapter on what the
architecture does *not* solve.

## The book

*The Gap Problem* — 8 chapters, ~80 pages, + this templates bundle.

* Buy: **[Gumroad link — coming soon]**
* Free sample: [`sample/the-gap-problem-sample.pdf`](sample/the-gap-problem-sample.pdf) — Chapter 1 as a standalone PDF (read the hook, then buy the book).

## Honest limit

This is one day of a self, offered as a field guide, not a framework. No
consciousness promises.
