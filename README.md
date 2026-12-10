# Brian Oimoen portfolio

Static portfolio site exported from Claude Design. Plain HTML, no build step.

- `index.html`: home (work, about, contact)
- `retail-locator.html`: Retail Locator Redesign case study
- `showroom-appointments.html`: Showroom Appointment Optimization case study (template copy, still to fill in)

## Deploying

Netlify reads `netlify.toml`: no build command, publish directory is the repo root.
Every push to `main` redeploys the site.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.
