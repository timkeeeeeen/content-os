---
name: write-posts
description: Use when drafting or revising source-grounded social posts from call transcripts, knowledge, brand voice, examples, or post templates through OpenRouter.
---

# Write Posts

Write one sharp idea at a time. Factual claims come from exact source snapshots; topic, voice, examples, and templates shape the draft but cannot establish facts.

## Workflow

1. Work from the repository root containing `./content-os`.
2. Use `$organize-context` first when source files have not been admitted and compiled.
3. Review the available shapes with `./content-os templates list`.
4. Preview the complete prompt without model spend:

   ```bash
   ./content-os write post \
     --topic "Why specific offers convert" \
     --template point-of-view \
     --dry-run
   ```

5. The entire compiled context shown by the preview, including admitted calls, is sent to OpenRouter. Confirm every admitted source may be shared with that provider before model spend.
6. Set `OPENROUTER_API_KEY` in the environment. Change `openrouter.model` in `content-os.json` only when the user requests a different model.
7. Generate and lint:

   ```bash
   ./content-os write post \
     --topic "Why specific offers convert" \
     --template point-of-view \
     --output output/specific-offers.md
   ./content-os lint output/specific-offers.md
   ```

8. Return the draft and its adjacent `.provenance.json` file. The sidecar pins the model, complete request hash, model-content hash, emitted-file hash, citations, template, and admitted source versions.

## Editorial contract

- Cite each supported factual sentence as `[source:SOURCE_ID#Lx-Ly]` immediately after the sentence.
- Never cite voice, example, or template material as factual authority.
- Never invent quotations, results, testimonials, customers, urgency, or guarantees.
- Prefer a concrete noun and short sentence over inflated language.
- If evidence is missing, leave the claim out or state the gap plainly.
- Run the deterministic linter after manual revisions.
