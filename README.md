# সহযাত্রী · Shohojatri — UI prototype

A clickable UI mockup of Shohojatri, a Bangla-first web app that supports families from a child's first developmental concern through long-term support. Everything here is static HTML: there is no backend, no login and no real data. All names and records are sample data.

## What's inside

| File | What it shows |
|---|---|
| `index.html` | Cover page linking to everything below |
| `Prototype (standalone).html` | The full clickable prototype in one self-contained file (works offline) |
| `Prototype.html` | The same prototype built from the separate source files (loads React and Babel from unpkg.com) |
| `Onboarding Screens.html` | Sign-up, log-in and role selection |
| `Screening Flow.html` | Questionnaire and the guided camera activities |
| `Results.html` | Result screens, sharing and nearby specialists |
| `Parent Report.html` / `Doctor Report.html` | Printable A4 reports |
| `Companion.html` | Child profile wizard, home, quick logs, dashboard |
| `Assistant Chat.html` | The AI assistant on mobile and desktop |
| `States.html` | Empty, loading and error states |
| `*.jsx`, `*.css`, `doc-page.js` | Screen sources used by the pages above |
| `_ds/` | Design-system tokens, components and self-hosted fonts |
| `assets/` | Logo files |

In the prototype, tap buttons and cards to move between screens. The map icon on the first screen opens a demo map that jumps to any part of the flow. Some screens have a বাংলা / English toggle.

## View it locally

`Prototype (standalone).html` opens directly in a browser. The other pages load their `.jsx` files with JavaScript, so serve the folder over HTTP:

```
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

It's a static site with no build step. Publish the repository root as-is:

- **Vercel**: import the repo, framework preset "Other", no build command, output directory `.`
- **Netlify**: import the repo or drag the folder onto app.netlify.com/drop; publish directory `.`
- **GitHub Pages**: Settings → Pages → deploy from branch `main`, folder `/ (root)`
