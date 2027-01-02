# Human Agency Protocol Website

The official website for humanagencyprotocol.org

## Project Structure

```
website/
├── src/
│   ├── content/
│   │   └── docs/          # Synced from ../content/<version>/ on every build
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── ContentLayout.astro
│   ├── pages/
│   │   ├── index.astro    # Homepage
│   │   ├── protocol.astro
│   │   ├── governance.astro
│   │   ├── changelog.astro
│   │   ├── review.astro
│   │   └── context.txt.ts
│   └── styles/
│       └── global.css
└── public/
```

## Commands

All commands are run from the root of the website directory:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |

## Content Management

The source of truth is `../content/<version>/`, where `<version>` is the `version` field in this directory's `package.json`. `npm run sync` (run automatically by `dev` and `build`) copies that whole directory into `src/content/docs/`. To publish a new spec version: bump `version` in `package.json`, add pages and nav entries for any new files, rebuild.

## Deployment

The site at humanagencyprotocol.org is served by Vercel from the committed `website/dist`; Vercel builds nothing.

- `.github/workflows/build-website.yml` builds the site on a push to `main` that touches the website or `content/`, and commits the result as `build: website artifact from <sha>`. Never commit `website/dist` by hand.
- That build is staged, not live. It goes live only through `.github/workflows/deploy-website.yml`, a release that a person authorises with a HAP ticket.

## Design System

- **Colors**: Near-monochrome with accent color `#6366f1`
- **Typography**: System fonts, responsive scaling
- **Layout**: 1200px max-width, generous spacing
- **Principles**: Simplicity, accessibility, performance

## License

MIT
