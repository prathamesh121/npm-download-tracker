# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-05

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 44,872,816 | -22.9% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 43,747,596 | -21.5% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 43,208,092 | -24.2% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 29,843,532 | -19.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 27,890,776 | -19.0% |
| 6 | [express](https://www.npmjs.com/package/express) | 18,989,502 | -29.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 10,968,130 | -41.8% |
| 8 | [next](https://www.npmjs.com/package/next) | 8,947,568 | -18.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,560,103 | -42.5% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,469,117 | -23.7% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 2,310,111 | -36.1% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,227,404 | -27.8% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,986,161 | -37.6% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,471,373 | -9.6% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,130,466 | -16.7% |
| 16 | [mongoose](https://www.npmjs.com/package/mongoose) | 724,772 | -36.3% |
| 17 | [koa](https://www.npmjs.com/package/koa) | 681,960 | -46.5% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 588,576 | -51.6% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 290,332 | -41.9% |
