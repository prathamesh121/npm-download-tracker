# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-28

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 72,322,797 | -5.1% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 70,048,034 | -2.3% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 68,824,391 | -5.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 47,855,463 | -3.4% |
| 5 | [react](https://www.npmjs.com/package/react) | 44,820,625 | -2.6% |
| 6 | [express](https://www.npmjs.com/package/express) | 31,717,526 | -8.3% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 21,074,964 | -12.8% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,877,547 | -1.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 10,567,047 | -13.5% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 4,132,009 | -1.0% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 4,062,520 | +2.3% |
| 12 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,005,251 | -4.7% |
| 13 | [vue](https://www.npmjs.com/package/vue) | 3,947,850 | -16.3% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,288,569 | +1.5% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,649,358 | -5.3% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,459,194 | -15.2% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,317,619 | -10.5% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,236,272 | -15.2% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 583,243 | -11.8% |
