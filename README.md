# tong-shu

Tong Shu almanac and date-selection app, served at [lelcodes.github.io/tong-shu](https://lelcodes.github.io/tong-shu/). Every almanac value is computed in the browser with [lunar-javascript](https://www.npmjs.com/package/lunar-javascript), and bundled source snapshots for 2020 to 2035 provide the cross-check. Built from [site-template](https://github.com/lelCodes/site-template) on **[@lelcodes/ui](https://www.npmjs.com/package/@lelcodes/ui)**.

## Usage

- `npm install` installs dependencies and wires the pre-push hook.
- `npm run dev` starts the Vite dev server.

## Where to Find Things

```
src/
├── App.tsx              shell: tabs, settings, header, footer
├── App.css              all styles
├── pages/
│   ├── date-view/       Date View tab: DateSelection.tsx, its table and sorting
│   ├── calendar-view/   Calendar View tab: Calendar.tsx
│   └── about/           About tab: About.tsx, Formulas.tsx, Sources.tsx
├── components/
│   ├── people-panel/    people and place inputs shared by the tabs
│   ├── pills/           rating and activity pills
│   └── RangePicker.tsx  date range picker
├── engine/              almanac calculations
├── data/                bundled source snapshots
├── format.ts            date and text formatting
├── route.ts             tab and URL hash routing
└── settings.ts          saved settings
```

## Included Tooling

| Item             | Definition                                                                                                                               |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run verify` | `lint` (ESLint + stylelint), `format:check` (Prettier), `test` (Vitest), and `build`                                                     |
| Pre-push hook    | [.githooks/pre-push](.githooks/pre-push) runs `npm run verify` before every push                                                         |
| Reusable CI      | [.github/workflows/ci.yml](.github/workflows/ci.yml) runs `verify`, the iPhone SE Playwright smoke gate and the AI-usage staleness check |
| Deploy workflow  | [.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml) publishes to GitHub Pages from `main`                           |

## Branch Flow

`dev` is the default working branch. `main` is deploy-only and is promoted from `dev` by pull request, which triggers the Pages deploy.

## AI Usage

See [AI-USAGE.md](AI-USAGE.md).

## License

GNU General Public License v3.0 or later. See [LICENSE](LICENSE). Copyright © 2026 lelCodes.
