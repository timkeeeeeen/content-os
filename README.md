# Content OS

A tiny, dependency-free content workflow for Codex. Load this repository in a Codex session and describe what you want; `AGENTS.md` routes the work through five focused skills and one Python CLI.

It can:

- combine exact call transcripts, knowledge, research, voice, examples, and templates into a cited context pack;
- write source-grounded posts through OpenRouter;
- render branded, print-ready lead magnets;
- render responsive landing and thank-you pages;
- import Signal Scout or generic CSV/JSON/JSONL engager exports and score them with transparent rules;
- lint content, citations, placeholders, generic AI phrasing, and basic HTML structure without a model.

## Start

Python 3.10+ is the only runtime requirement.

```bash
./content-os init \
  --brand-name "Your Brand" \
  --primary "#6750A4" \
  --accent "#F4B942"

./content-os context add calls/founder-call.txt --kind call
./content-os context add knowledge/positioning.md --kind knowledge
./content-os context compile

export OPENROUTER_API_KEY="..."
./content-os write post --topic "Your sharp idea" --template point-of-view
```

Run `./content-os --help` for every command and `./content-os templates list` for bundled templates.

## Commands

```text
init
context add|compile
write post
make lead-magnet|funnel
lint
engagers import|qualify
templates list
```

Generated model outputs receive a `.provenance.json` sidecar containing the model, complete OpenRouter request hash, model-content hash, emitted-file hash, citations, template, and exact admitted source versions. AI-generated funnels attach one sidecar to each emitted page.

## Privacy

`.content-os/` holds source snapshots and may hold private engager data. It is ignored by Git; the directory is created with mode `0700` and private files with `0600`. No Signal Scout or OpenRouter credential is bundled or stored.

For AI generation, the entire compiled context pack—including admitted call transcripts—is sent to OpenRouter. Use `--dry-run` to inspect the exact prompt and admit only sources you are authorized to share with the configured provider and model. Custom OpenRouter endpoints must use HTTPS; plain HTTP is accepted only on loopback addresses for local testing.

## License

MIT. Templates and renderers are original, clean-room assets inspired only by general conversion and accessibility principles.
