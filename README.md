# vetapp-site

Public marketing site for VetApp, clinic management software for veterinarians.

A single static page (`index.html`) in English and Albanian, with no build step.
The language switch lives in the page script: English text is in the HTML, the
Albanian strings are in the `SQ` object. Change both when you change copy.

The look follows the app's own theme (react-ui-kit `createAppTheme`): the
colour tokens at the top of the `<style>` block mirror it. Product shots in
`img/` are `<lang>-<page>.webp`, taken from the pitch screenshots (fictional
data only) and swapped with the language.

## Preview locally

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Hosting

Live at <https://vetapp.al> (and `www.vetapp.al`, which redirects there),
served by a Cloudflare Worker named `vetapp-site` (static assets, Workers
Builds connected to this repo, no build command, production branch `main`).
Every push to `main` deploys; pull requests get a preview build.
`wrangler.jsonc` configures the Worker, `.assetsignore` keeps repo files
(README, config) from being served, and `_headers` sets the security headers.

DNS for `vetapp.al` is on Cloudflare (registrar: host.al). `app.vetapp.al` is
reserved for the app for new clinics; don't point it at this site.

## Rules

- No real clinic data or the current clinic's name, in copy or screenshots.
- Placeholders still to fill: price. The contact address
  `hello@vetapp.al` relies on Cloudflare Email Routing.
