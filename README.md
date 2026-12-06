# সহযাত্রী · Shohojatri — UI Prototype

Clickable UI prototype for Shohojatri, an app that supports families from a child's first developmental concern through long-term support.

The prototype is static HTML with no backend. All names, records and figures are sample data.

## Contents

```
.
├── index.html                        Cover page (served at /home)
├── vercel.json                       Routing and headers for Vercel
├── ui prototype/
│   ├── Prototype (standalone).html   Clickable prototype, self-contained
│   ├── Onboarding Screens.html       Screen overviews by area
│   ├── Screening Flow.html
│   ├── Results.html
│   ├── Companion.html
│   ├── Assistant Chat.html
│   ├── States.html
│   ├── Parent Report.html            Printable A4 reports
│   ├── Doctor Report.html
│   └── *.jsx, *.css, doc-page.js     Screen sources
├── _ds/                              Design tokens, components, fonts
└── assets/                           Logos
```

## Usage

**Prototype.** `Prototype (standalone).html` runs on its own and works offline. Select buttons and cards to move between screens; on the camera-activity and analysis screens, tap anywhere to continue. The map button on the splash screen jumps to any section.

**Overview pages.** Each page lays out every screen in one area side by side for review. They are not interactive.

## Running locally

The standalone prototype opens directly in a browser. The overview pages load their sources over HTTP, so serve the repository root:

```
python -m http.server 8000
```

Then open http://localhost:8000 for the cover page.

## Deployment

The site deploys to Vercel as static files, with no build step.

1. Import this repository in Vercel.
2. Set **Framework Preset** to **Other** and leave the build command and output directory empty.
3. Deploy. Each push to `main` redeploys.

`vercel.json` redirects `/` and `/prototype` to the prototype, serves the cover page at `/home`, and sets `X-Robots-Tag: noindex` on every response.

## Disclaimer

This is a design prototype. It does not screen, assess or diagnose anyone.
