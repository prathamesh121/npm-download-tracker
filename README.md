# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-06

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 44,845,756 | +9.9% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 43,174,584 | +13.1% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 42,678,016 | +13.5% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 29,624,543 | +15.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 27,461,097 | +14.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 18,783,925 | +12.8% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 10,826,140 | +12.9% |
| 8 | [next](https://www.npmjs.com/package/next) | 8,771,610 | +11.4% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,439,564 | +8.4% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,457,773 | +11.6% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 2,302,215 | +7.9% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,230,877 | +11.9% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 2,007,281 | +19.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,512,687 | +12.8% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,050,054 | +9.0% |
| 16 | [mongoose](https://www.npmjs.com/package/mongoose) | 762,546 | +25.3% |
| 17 | [koa](https://www.npmjs.com/package/koa) | 696,241 | +21.3% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 568,285 | +9.4% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 311,474 | +7.7% |
