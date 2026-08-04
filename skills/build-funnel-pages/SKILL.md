---
name: build-funnel-pages
description: Use when creating a branded opt-in landing page and thank-you page for a lead magnet, including responsive conversion layout, email capture, and asset delivery.
---

# Build Funnel Pages

Generate two self-contained static pages from the brand tokens in `content-os.json`. The pages use the Owned Funnel Builder's core outcomes: clear first-fold promise, one obvious action, tangible contents, strong hierarchy, calm forms, and deliberate mobile composition.

## Workflow

1. Work from the repository root containing `./content-os`.
2. Obtain the email form endpoint from the user's email provider. Do not invent a working submission URL.
3. For reviewed copy, create a JSON file with these keys:

   ```json
   {
     "eyebrow": "Free field guide",
     "headline": "A specific outcome",
     "subheadline": "Who it helps and how.",
     "bullets": ["Outcome one", "Outcome two", "Outcome three"],
     "cta": "Send me the guide",
     "thank_you_headline": "The guide is yours",
     "thank_you_body": "What happens next.",
     "next_step_label": "Read the guide now"
   }
   ```

4. Render both pages:

   ```bash
   ./content-os make funnel \
     --offer "The Useful Guide" \
     --copy drafts/funnel.json \
     --form-action "https://provider.example/form" \
     --asset-url "../useful-guide.html" \
     --output-dir output/funnel
   ```

   Omit `--copy` to have OpenRouter draft the JSON from the compiled context.

5. Run `./content-os lint output/funnel` and inspect `index.html` plus `thank-you.html` at mobile and desktop widths.

## Page contract

- Put promise, audience, and action in the first viewport.
- Use one primary CTA, a labeled email input, and a minimum 44px target.
- Keep text widths constrained, sections rhythmic, and mobile single-column.
- Never fabricate testimonials, logos, metrics, scarcity, or guarantees.
- The static output does not send email itself; the supplied form endpoint owns capture and delivery.
