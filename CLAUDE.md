# CLAUDE.md

SQL Playground: a fork of sqliteviz (Apache-2.0), customized for the SQL for Data
Analytics course. Live at sql.lukebarousse.com. Deploy steps: `DEPLOY.md`.

## Code

- Vue 3 + Vite static SPA, hash router. `npm run dev`, `npm run build` (output `dist`).
- Remotes: `origin` = lukebarousse/sql-playground (branch `master`), `upstream` =
  lana-k/sqliteviz (pull updates from here).
- Custom code: `src/lib/datasets.js`, `src/lib/theme.js`,
  `src/components/DatasetSwitcher.vue`, `src/components/ThemeToggle.vue`, plus edits to
  `router.js`, `LoadView.vue`, `MainMenu.vue` and `variables.css`. Expect merge conflicts
  there when pulling upstream.
- Datasets: `public/datasets.json` (static, no rebuild needed). Its `default` key loads
  for first-time visitors. Deep links resolve against it: `#/d/jobs`, `#/d/invoices`.
- localStorage: `sqliteviz.lastLoad` (last dataset, restored on refresh),
  `sqliteviz.theme`.

## Build gotchas

- Local build fails with `@rollup/rollup-darwin-arm64` missing: run
  `npm i @rollup/rollup-darwin-arm64`, but do NOT commit it to `package.json`. It breaks
  the Linux build on Cloudflare.
- Cloudflare Pages: build command `npm run build`, output directory exactly `dist` (a
  leading space gives "Output directory not found"), env `NODE_VERSION=22`. Pushes to
  `master` deploy automatically.
- `build.sourcemap: false` in `vite.config.js` stays: the vendor map is ~25 MB and hits
  Cloudflare's 25 MiB per-file limit.
- To deploy the latest commit by hand: Deployments -> Create deployment. "Retry
  deployment" re-runs the old commit.
- Error 1014 "CNAME Cross-User Banned": the domain's DNS zone sits in a different
  Cloudflare account than the Pages project. A CNAME alone is not enough. Also add the
  hostname in the Pages project: Custom domains -> Set up a custom domain -> "My DNS
  provider" -> Begin CNAME setup. Never choose the DNS transfer option: it moves the whole
  zone.
