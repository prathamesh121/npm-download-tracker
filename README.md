# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-16

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 91,434,094 | +13.8% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 83,896,450 | +2.5% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 79,579,507 | +1.4% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 54,209,563 | +3.9% |
| 5 | [react](https://www.npmjs.com/package/react) | 49,770,980 | +2.2% |
| 6 | [express](https://www.npmjs.com/package/express) | 38,904,013 | -0.4% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,853,010 | -1.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 16,121,147 | +4.2% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,905,104 | -0.4% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 5,075,678 | +2.9% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,781,792 | +0.1% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,678,155 | +2.4% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,473,659 | +4.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,276,954 | +7.3% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 2,010,288 | +2.8% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 2,008,360 | +4.0% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,684,280 | +1.9% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,624,073 | -11.0% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 676,747 | +3.4% |
