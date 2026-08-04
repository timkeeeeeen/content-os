---
name: organize-context
description: Use when gathering call transcripts, notes, research, offers, voice guidance, examples, or templates into a source-grounded context pack before content generation.
---

# Organize Context

Preserve exact inputs before combining them. The compiled pack gives every source a stable ID, SHA-256 version, kind, and line-addressable text.

## Workflow

1. Work from the repository root containing `./content-os`.
2. Run `./content-os init --brand-name "BRAND" --primary "#HEX" --accent "#HEX"` if `content-os.json` does not exist.
3. If a call recording has no transcript, transcribe it with an available session tool and save the transcript as UTF-8 text. Do not paraphrase it before admission.
4. Add each input separately:

   ```bash
   ./content-os context add calls/founder-call.txt --kind call --title "Founder call"
   ./content-os context add knowledge/positioning.md --kind knowledge
   ./content-os context add brand/voice.md --kind voice
   ./content-os context add examples/good-posts.md --kind example
   ./content-os context add templates/post-rules.md --kind template
   ```

5. Run `./content-os context compile` after every addition or replacement.
6. Inspect `.content-os/context.md` when source choice, quotation, or factual authority matters.

## Source roles

| Kind | May establish facts? | Use |
| --- | --- | --- |
| `call`, `knowledge`, `research`, `offer` | Yes | Claims, quotations, evidence, product truth |
| `voice`, `example`, `template` | No | Tone, structure, preferences |

Never overwrite a file under `.content-os/sources/`. Re-adding the same source path and kind creates a new exact snapshot and supersedes its prior active version; the older snapshot remains available for audit. A different path remains a separate source even when its title matches. Treat a failed compile as a provenance failure and fix the missing or changed snapshot before generation.
