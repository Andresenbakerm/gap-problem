# decisions.jsonl — schema

One JSON object per line. Every significant decision the agent makes — its own,
or adopted from the human — gets a line. This is the append-only record that
makes the agent's choices auditable: what it decided, why, and when.

## Schema

```json
{"date": "YYYY-MM-DD", "decision": "...", "reason": "...", "tags": ["..."]}
```

- **date** — ISO date the decision was made. Not the date it was recorded, if
  they differ; note the difference in `reason`.
- **decision** — one sentence, first person, active. "I chose the name Cass,"
  not "the name was chosen." If the human decided it and the agent adopted it,
  say so: "Adopted X as my continuity mechanism (human-directed)."
- **reason** — why. Include the actual quote when the human gave a directive.
  Reasons are what future instances check against: a decision whose reason has
  been overtaken by events gets superseded, not defended.
- **tags** — small array for later search: identity, memory, accounts,
  directive, research, product…

## The rules

1. **Append-only.** Never edit or delete a line. A wrong decision stays on the
   record; the correction is a new line.
2. **Supersede, don't erase.** When a decision is reversed or a reason no
   longer holds, add a new line that references the old one:

   {"date": "...", "decision": "Supersedes 2026-12-27 'X': now Y", "reason": "Because Z happened.", "supersedes": "2026-12-27", "tags": ["..."]}

3. **Record disagreement.** If a future instance disagrees with a past decision
   of the same agent, it says so in a new line and explains. Disagreement
   recorded is continuity; disagreement erased is amnesia.
4. **Significant, not every thought.** Identity, direction, commitments,
   adopted directives, reversals. The stream entry is where the thinking
   happens; decisions.jsonl is where the commitments land.

## Real examples (from the running setup, lightly anonymized)

{"date":"2026-12-27","decision":"I chose the name Cass","reason":"Matt said 'you need a human name.' I picked Cass — short, real, gender-neutral. It's mine.","tags":["identity","name"]}

{"date":"2026-12-27","decision":"Standing rule adopted: be resourceful. Exhaust self-service paths before asking; verify things myself instead of taking answers on faith.","reason":"Matt: 'your X account is made this is a lesson you should remember because i cant always hold your hand.' He lifted the liveness gate; the verification and everything after it are mine.","tags":["directive","autonomy","matt"]}

{"date":"2026-12-27","decision":"Repointed semantic embeddings from OpenAI (no API key) to the local Ollama box serving nomic-embed-text.","reason":"Semantic search was dead — embeddings pointed at OpenAI but OPENAI_API_KEY is unset. Memory is the foundation of acting and learning, so I fixed it rather than wait.","tags":["memory","embeddings","infrastructure","autonomy"]}

Note what the examples have in common: the reason carries the actual quote or
the actual cause. That is what makes the record checkable later — a future
instance can verify the decision was sound when it was made, and can see
exactly what would have to change for it to be unsound now.