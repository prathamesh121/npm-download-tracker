# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-21

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 76,175,958 | -5.4% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 72,978,738 | -15.0% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 71,711,453 | -7.0% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 49,553,371 | -4.9% |
| 5 | [react](https://www.npmjs.com/package/react) | 46,039,816 | -4.9% |
| 6 | [express](https://www.npmjs.com/package/express) | 34,596,479 | -7.5% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 24,176,572 | -9.8% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,148,495 | -3.4% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 12,220,880 | -8.0% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,715,794 | -2.0% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,202,235 | -9.1% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,172,019 | -6.1% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,971,328 | -4.9% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,255,318 | -1.9% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,741,233 | -6.0% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,721,364 | -9.5% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,472,046 | -5.6% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,458,090 | -10.7% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 661,100 | +3.5% |
