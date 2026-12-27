# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-26

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 50,656,689 | +13.7% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 50,088,746 | +13.6% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 49,758,955 | +13.9% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 34,274,134 | +11.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 32,183,478 | +13.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 20,673,109 | +9.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 11,933,485 | +10.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 10,674,090 | +15.9% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 6,125,278 | +5.8% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,757,277 | +17.1% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 2,657,481 | +19.5% |
| 12 | [vue](https://www.npmjs.com/package/vue) | 2,577,418 | +3.6% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 2,189,339 | +15.6% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,779,675 | +19.6% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,271,775 | +14.3% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 823,908 | +7.8% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 696,774 | +1.4% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 642,342 | +4.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 367,854 | +18.0% |
