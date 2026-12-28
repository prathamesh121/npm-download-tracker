# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-27

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 51,543,672 | +19.4% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 51,183,849 | +18.8% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 49,976,505 | +14.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 34,834,496 | +15.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 32,783,912 | +17.9% |
| 6 | [express](https://www.npmjs.com/package/express) | 21,244,709 | +15.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 12,348,588 | +17.4% |
| 8 | [next](https://www.npmjs.com/package/next) | 10,931,758 | +19.9% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 6,468,040 | +14.2% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,845,927 | +21.8% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 2,779,117 | +25.7% |
| 12 | [vue](https://www.npmjs.com/package/vue) | 2,580,681 | -0.5% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 2,341,998 | +20.4% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,748,333 | +16.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,260,367 | +19.2% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 928,987 | +27.3% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 727,518 | +5.9% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 664,620 | +15.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 351,410 | +10.7% |
