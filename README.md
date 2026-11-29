# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-11-28

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 40,819,475 | -8.1% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 38,163,343 | -6.6% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 37,594,266 | -7.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 25,702,197 | -6.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 24,014,305 | -8.9% |
| 6 | [express](https://www.npmjs.com/package/express) | 16,647,545 | -7.1% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 9,585,461 | -8.0% |
| 8 | [next](https://www.npmjs.com/package/next) | 7,877,094 | -15.2% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,017,496 | -9.3% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,201,770 | -6.9% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 2,133,381 | -2.5% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 1,993,486 | -5.4% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,686,581 | -11.5% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,341,136 | +0.0% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 963,392 | +0.1% |
| 16 | [mongoose](https://www.npmjs.com/package/mongoose) | 608,696 | -4.0% |
| 17 | [koa](https://www.npmjs.com/package/koa) | 573,966 | -11.0% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 519,313 | -2.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 289,191 | +2.5% |
