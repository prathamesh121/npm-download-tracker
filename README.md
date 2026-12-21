# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-20

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 43,564,910 | -4.9% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 43,155,720 | -2.0% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 43,066,312 | -3.2% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 30,084,539 | -1.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 27,799,010 | -2.3% |
| 6 | [express](https://www.npmjs.com/package/express) | 18,479,109 | -3.6% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 10,522,353 | -4.6% |
| 8 | [next](https://www.npmjs.com/package/next) | 9,120,860 | +0.0% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,661,547 | +1.0% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 2,594,437 | +17.8% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 2,337,515 | -4.3% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,210,173 | -4.2% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,944,726 | -0.9% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,505,471 | -0.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,057,145 | +3.3% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 729,567 | -4.3% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 686,754 | -2.0% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 575,283 | -6.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 317,513 | +6.4% |
