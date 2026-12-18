# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-17

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 90,765,139 | +13.4% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 81,737,967 | +0.2% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 76,800,244 | -2.3% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 53,036,596 | +2.1% |
| 5 | [react](https://www.npmjs.com/package/react) | 48,543,513 | +0.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 37,742,037 | -2.1% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,198,788 | -1.3% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,472,125 | -0.1% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,416,944 | -1.5% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 5,017,009 | +3.1% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,635,315 | +0.3% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,418,340 | -1.3% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,377,335 | +2.3% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,189,176 | +1.0% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,941,892 | +3.8% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,936,753 | +2.8% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,660,930 | -1.6% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,545,337 | -4.8% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 700,308 | +3.4% |
