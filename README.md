# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-08

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 80,663,793 | +11.1% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 78,590,362 | +8.8% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 77,694,004 | +10.1% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 51,609,223 | +10.7% |
| 5 | [react](https://www.npmjs.com/package/react) | 48,067,315 | +10.9% |
| 6 | [express](https://www.npmjs.com/package/express) | 38,534,334 | +11.8% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,696,517 | +10.2% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,421,882 | +9.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,737,695 | +6.5% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,982,361 | +10.1% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,625,472 | +9.6% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,505,632 | +9.9% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,195,634 | +6.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,131,251 | +4.5% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 1,950,530 | +16.0% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,942,103 | +15.4% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,715,692 | +11.9% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,547,887 | +0.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 646,357 | +1.6% |
