# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-09

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 81,848,650 | -0.9% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 80,317,423 | -1.3% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 78,451,474 | -2.8% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 52,194,852 | -1.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 48,684,496 | -2.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 39,056,005 | -0.9% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 28,153,813 | -1.4% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,475,770 | -4.9% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,962,780 | -3.9% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,934,658 | -2.1% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,776,488 | -3.2% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,569,289 | -3.4% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,302,478 | -5.9% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,123,019 | -4.3% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 1,954,765 | +1.2% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,931,299 | +1.4% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,824,942 | +7.8% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,653,428 | -3.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 654,330 | -4.8% |
