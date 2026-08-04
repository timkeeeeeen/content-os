---
name: make-lead-magnets
description: Use when turning source material or an idea into a branded field guide, checklist, worksheet, swipe file, printable HTML asset, or PDF-ready lead magnet.
---

# Make Lead Magnets

Create a useful standalone asset, not a long sales pitch. The renderer produces responsive, self-contained HTML with the brand colors from `content-os.json` and print CSS for saving as PDF.

## Workflow

1. Work from the repository root containing `./content-os`.
2. Run `./content-os templates list` and choose `field-guide`, `checklist`, `worksheet`, or `swipe-file`.
3. Prefer reviewed Markdown when the copy already exists:

   ```bash
   ./content-os make lead-magnet \
     --title "The Useful Guide" \
     --content drafts/useful-guide.md \
     --output output/useful-guide.html
   ```

4. Generate through OpenRouter when only the topic exists:

   ```bash
   ./content-os make lead-magnet \
     --title "The Useful Guide" \
     --topic "How small teams turn one insight into a week of content" \
     --template field-guide \
     --output output/useful-guide.html
   ```

5. Run `./content-os lint output/useful-guide.html`.
6. Open the HTML in a browser to inspect it. Use the browser's Print → Save as PDF when a PDF is needed.

## Asset contract

- Lead with the promised result and intended reader.
- Give enough practical value to use the asset without a sales call.
- Use supported examples and citations; never invent proof.
- Preserve one `h1`, ordered headings, readable measure, strong contrast, and mobile stacking.
- Keep the brand palette semantic: background, foreground, primary, accent, muted, and border.
- Leave external fonts, JavaScript, trackers, and build tooling out of the deliverable.
