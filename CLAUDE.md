# CLAUDE.md — Website project context

## What this project is
A single-page marketing website for a honey import/distribution business,
based in the Seattle area, importing single-origin organic raw honey from
one producer in India and selling wholesale (drums & pails) to meaderies,
craft food manufacturers, bakeries, and distributors.

## Repo structure
- `index.html` — the ENTIRE website (HTML + CSS inline, one file). No build step.
- `netlify.toml` — deploy config (static, publish from root).
- Fonts load from Google Fonts (Fraunces for display, Inter for body).

## How deploys work
Connected to Netlify via GitHub. **Every push to `main` auto-deploys in ~30s.**
So the workflow after any edit is: edit index.html → commit → push. Done.

## Brand + design rules (keep consistent)
- Colors (CSS variables already defined in index.html):
  --ink #2A1E12 (text), --amber #C87B1E (primary accent),
  --amber-deep #A45E12, --honey #E8A93C, --cream #FBF6EC (bg),
  --green #4A6B3A (verification checks).
- Fonts: Fraunces (serif) for headlines, Inter (sans) for body.
- Tone: warm, credible, understated. NOT salesy or hype-y.
- Section labels (eyebrows) stay small, muted, uppercase — subordinate to headlines.
- Honeycomb motif used sparingly as a signature, never busy.

## Content rules — IMPORTANT for honesty/compliance
- Only claim certifications we actually hold. Currently pending confirmation
  from supplier: USDA Organic, "raw" (needs <115F / 46C processing confirmed),
  True Source. Do NOT add certification claims not yet verified.
- "FDA certified/compliant" is fine; do not write "FDA registered."
- Spec numbers (moisture 17.8%, extra light amber, etc.) come from real lab
  reports — don't invent new numbers.
- Never use "cheapest" or pure price-war language; position on quality,
  single-origin, verification, local service, and competitive (not lowest) price.

## Placeholders to fill in (search & replace)
- `[Your Company]` — company name (nav + footer)
- `[email@yourcompany.com]` — contact email
- `[phone]` — contact phone

## Workflow instructions for Claude Code
- After making requested edits to index.html, always commit with a clear
  message and push to origin main (this triggers the Netlify deploy).
- Ask before adding new external dependencies or scripts — keep the site a
  single self-contained file unless told otherwise.
- Keep it a static site. No frameworks, no build tooling.
