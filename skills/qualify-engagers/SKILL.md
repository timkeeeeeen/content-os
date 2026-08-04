---
name: qualify-engagers
description: Use when importing social engagers from Signal Scout or CSV, JSON, or JSONL; deduplicating people; scoring ICP fit; or explaining qualification evidence from the CLI.
---

# Qualify Engagers

Keep qualification local, deterministic, and reviewable. The same person and profile produce the same score; no model makes the decision.

## Workflow

1. Work from the repository root containing `./content-os`.
2. Export from Signal Scout when it is available:

   ```bash
   ./signal-scout listen export --format csv --include-pii > .content-os/engagers-private.csv
   ```

   Otherwise use any CSV, JSON array, Signal Scout `{ "people": [...] }`, generic `{ "items": [...] }`, or JSONL file. Common snake_case and camelCase fields are accepted; Signal Scout high-intent evidence is preserved.

3. Import and deduplicate:

   ```bash
   ./content-os engagers import .content-os/engagers-private.csv
   ```

   Normalized profile URL is the strongest identity key, followed by email, provider ID, then name plus company. The private local store is `.content-os/engagers.json` with mode `0600`.

4. Score and export:

   ```bash
   ./content-os engagers qualify \
     --role-keywords "founder,owner,ceo,head of growth" \
     --company-keywords "saas,software,agency" \
     --exclude-keywords "recruiter,student" \
     --minimum-score 60 \
     --format csv \
     --output .content-os/qualified-engagers.csv
   ```

5. Inspect `reasons` before acting. JSON is best for review: `./content-os engagers qualify --format json`.

## Scoring

| Evidence | Points |
| --- | ---: |
| Role match | +35 |
| Company match | +15 |
| Industry match | +10 |
| Commented | +15 |
| High-intent comment | +20 |
| Repeat engagement | +10 |
| Multiple posts | +10 |
| Engaged in seven days | +5 |
| Excluded term | -50 |

The result is clamped to 0–100. Treat it as prioritization evidence, not permission to contact someone. Do not commit private engager exports or provider credentials.
