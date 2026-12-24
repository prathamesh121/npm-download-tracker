# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-23

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 86,634,411 | +3.3% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 82,484,732 | +3.7% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 82,402,367 | -9.9% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 56,271,772 | +3.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 52,546,062 | +5.6% |
| 6 | [express](https://www.npmjs.com/package/express) | 38,290,017 | -1.6% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 26,276,517 | -5.7% |
| 8 | [next](https://www.npmjs.com/package/next) | 17,546,270 | +8.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,075,829 | -6.0% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,929,812 | -2.9% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 4,870,420 | +4.1% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 4,754,807 | +6.3% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,735,904 | -1.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,608,265 | +14.6% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 2,038,965 | +1.5% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,852,665 | -7.8% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,597,097 | -1.7% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,586,084 | -5.8% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 691,456 | +2.2% |
