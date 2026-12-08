# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-07

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 78,206,115 | +105.1% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 75,594,785 | +83.5% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 74,502,184 | +91.4% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 50,181,300 | +89.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 46,711,061 | +91.2% |
| 6 | [express](https://www.npmjs.com/package/express) | 36,674,434 | +114.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 26,263,592 | +165.5% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,997,342 | +89.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,108,506 | +154.1% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,873,357 | +127.0% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,464,058 | +151.7% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,357,696 | +93.3% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,081,638 | +98.2% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,168,693 | +64.5% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,819,190 | +100.1% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,809,734 | +181.3% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,622,050 | +142.6% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,581,202 | +202.7% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 658,201 | +129.4% |
