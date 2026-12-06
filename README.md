# সহযাত্রী · Shohojatri — UI prototype

A clickable UI mockup of Shohojatri, an app that supports families from a child's first developmental concern through long-term support. 

## What's inside

| Path | What it is |
|---|---|
| `index.html` | Cover page linking to everything in `ui prototype/` |
| `ui prototype/Prototype (standalone).html` | **The clickable prototype**, in one self-contained file (works offline, opens with a double-click) |
| `ui prototype/Onboarding Screens.html` | Sign-up, log-in and role selection |
| `ui prototype/Screening Flow.html` | Questionnaire and the guided camera activities |
| `ui prototype/Results.html` | Result screens, sharing and nearby specialists |
| `ui prototype/Parent Report.html`, `Doctor Report.html` | Printable A4 reports (the prototype also shows these) |
| `ui prototype/Companion.html` | Child profile wizard, home, quick logs, dashboard |
| `ui prototype/Assistant Chat.html` | The AI assistant on mobile and desktop |
| `ui prototype/States.html` | Empty, loading and error states |
| `ui prototype/*.jsx`, `*.css`, `doc-page.js` | Screen sources used by the pages above |
| `_ds/` | Design-system tokens, components and self-hosted fonts |
| `assets/` | Logo files |

The overview pages (Onboarding, Screening Flow, Results, Companion, Assistant Chat, States) lay many screens out side by side; they are for looking, not clicking. To click through the app, open the standalone prototype: tap buttons and cards to move between screens, and tap anywhere on the camera-game and "analysing" screens to continue. The map icon on the first screen jumps to any part of the flow.

## View it locally

`ui prototype/Prototype (standalone).html` opens directly in a browser. The overview pages load their `.jsx` files with JavaScript, so serve the folder over HTTP:

```
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy (Vercel)

It's a static site with no build step. `vercel.json` sends the site root (and `/prototype`) straight to the clickable prototype, serves this cover page at `/home`, and asks search engines not to index the demo.

On vercel.com: **Add New → Project**, import this GitHub repo, set **Framework Preset** to **Other**, leave the build command and output directory empty, and deploy. Every push to `main` redeploys.
