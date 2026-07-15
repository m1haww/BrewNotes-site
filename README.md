# BrewNotes — landing site

A single-file, inline-styled static landing page for the **BrewNotes** Android app: a barista's brew journal with method recipes and timers, a bean library, and a dial-in log.

## Structure

- `index.html` — the entire site (all styles inline, no external CSS/JS/CDNs)
- `logo.png` — brand mark (referenced by the nav and footer)
- `package.json` — uses [`serve`](https://www.npmjs.com/package/serve) to host the static file
- `railway.json` — Railway deploy config (NIXPACKS + `npm start`)

## Run locally

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

The `PORT` env var is respected (Railway sets it automatically in production).
