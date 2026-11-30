# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-11-29

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 41,192,681 | -2.9% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 38,925,219 | -1.0% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 38,132,078 | -1.5% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 26,435,851 | +1.7% |
| 5 | [react](https://www.npmjs.com/package/react) | 24,436,761 | -2.2% |
| 6 | [express](https://www.npmjs.com/package/express) | 17,140,967 | -0.6% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 9,892,188 | -1.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 7,915,639 | -10.9% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,158,944 | -4.5% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,254,354 | -4.2% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 2,147,006 | +2.7% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,059,225 | -2.2% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,773,377 | -6.8% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,318,371 | +1.5% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 908,934 | -0.0% |
| 16 | [mongoose](https://www.npmjs.com/package/mongoose) | 668,639 | -0.4% |
| 17 | [koa](https://www.npmjs.com/package/koa) | 643,244 | -2.8% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 522,447 | +1.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 286,976 | +2.4% |
