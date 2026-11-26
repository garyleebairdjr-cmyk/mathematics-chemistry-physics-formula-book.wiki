# Development

## Run it locally

You need [Node.js](https://nodejs.org/) 20 or newer.

```bash
git clone https://github.com/garyleebairdjr-cmyk/mathematics-chemistry-physics-formula-book.git
cd mathematics-chemistry-physics-formula-book
npm install
npm run dev        # → http://localhost:5173
```

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check and build the static site into `dist/` |
| `npm run preview` | Serve the built site locally |
| `npm test` | Check every calculator against known answers, and check the content |
| `npm run lint` | Lint the code |
| `npm run voices` | Start the local neural voice server |

The site is fully static, so `dist/` can be hosted anywhere. To host it under a sub-path, build with `BASE_PATH=/your-path/ npm run build`.

For the Android and iPhone apps, see [[Phone Apps|Phone-Apps]].

## Deployment

Every push to `main` is linted, tested, built, and published to GitHub Pages by [`.github/workflows/deploy.yml`](https://github.com/garyleebairdjr-cmyk/mathematics-chemistry-physics-formula-book/blob/main/.github/workflows/deploy.yml).

## Where things live

```
src/data/        The book itself: chapters, formulas, examples, practice (plain TypeScript)
src/lib/calc/    Calculator engine, one file per subject
src/lib/speech/  Guided lessons and voices
src/lib/native.ts  Phone-app glue (status bar, splash screen, Back button)
src/routes/      Pages: library, lab, atlas, calculators, read/$slug
android/, ios/   Capacitor native projects
tests/           Calculator and content checks
```

## Contributing

Corrections, clearer explanations, new chapters, and new calculators are all welcome. Most contributions are a single-file edit under `src/data/`. See [CONTRIBUTING.md](https://github.com/garyleebairdjr-cmyk/mathematics-chemistry-physics-formula-book/blob/main/CONTRIBUTING.md) for how to add a chapter, a formula, or a calculator.

Before opening a pull request, run `npm run lint && npm test && npm run build`.
