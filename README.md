# Company Website

Single-page marketing site for the honey import business.

## Structure

```
/
├── index.html      ← the entire website (HTML + CSS in one file)
├── netlify.toml    ← Netlify build/deploy config
└── README.md       ← this file
```

The whole site is a single self-contained `index.html` — no build step, no dependencies.
Fonts load from Google Fonts; everything else is inline.

## How to edit

1. Open `index.html` in any text editor (VS Code recommended).
2. Change text/content directly. Placeholders to fill in:
   - `[Your Company]` — company name (appears in nav + footer)
   - `[email@yourcompany.com]` — contact email
   - `[phone]` — contact phone
3. Commit and push to GitHub. Netlify auto-deploys within ~30 seconds.

## How it deploys

Connected to Netlify via GitHub. Every push to the `main` branch triggers an
automatic deploy. No manual drag-and-drop needed once connected.

## Contact form

The form currently shows a confirmation message but does not send submissions
anywhere yet. To receive submissions, add `name="contact" netlify` to the
`<form>` tag (Netlify Forms) and redeploy — submissions then appear in the
Netlify dashboard under "Forms".
