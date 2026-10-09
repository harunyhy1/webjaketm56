# AGENTS.md

## Repo shape

- Static single-page site: everything lives in `index.html` (HTML + `<style>` CSS + inline `<script>`). No build, no package.json, no framework, no tests, no CI.
- Product images and logo are in `img/`. The logo filename is `img/logo (2).png` — spaces and parentheses, referenced verbatim in the markup; don't rename it casually.
- UI copy and content are Indonesian (`<html lang="id">`). Keep new user-facing text in Indonesian.

## Running / verifying

- No commands to run. Preview by opening `index.html` directly, or use VS Code Live Server (`.vscode/settings.json` pins it to port 5501).
- Verification is visual: reload the page and check the affected section at desktop and <768px width (the CSS has a single mobile breakpoint at 768px).

## Conventions and gotchas

- Most styling belongs in the `<style>` block at the top using the CSS variables in `:root` (`--primary-olive`, `--accent-gold`, `--accent-orange`, ...). Exception: the `#size-chart` section uses inline `style=` attributes — follow whichever pattern the section you're editing already uses rather than mixing.
- The order form has no backend. Submitting builds a message and opens `https://wa.me/<number>?text=...` in a new tab. The WhatsApp number (`6288808057841`), Dana payment number, and payment instructions are hard-coded in the inline script and also appear in the HTML — keep them in sync if one changes.
- Product names/prices are duplicated in three places: product cards, the `<select>` options in the order form, and (implicitly) the WhatsApp message. Update all of them together.
- Prices are in Indonesian format (`Rp 200.000`), sizes are `S/M/L/XL`.
