# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-01

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 82,588,205 | +9.4% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 81,368,221 | +3.2% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 80,699,463 | +9.8% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 53,137,484 | +12.2% |
| 5 | [react](https://www.npmjs.com/package/react) | 49,879,386 | +11.2% |
| 6 | [express](https://www.npmjs.com/package/express) | 39,419,007 | +9.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 28,539,600 | +6.6% |
| 8 | [next](https://www.npmjs.com/package/next) | 16,268,854 | +8.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 14,535,481 | +7.6% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 5,038,505 | +8.6% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,936,808 | +9.3% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,731,626 | +9.3% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,571,227 | +11.4% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,217,837 | +9.1% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 1,930,825 | +8.6% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,904,823 | +11.3% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,714,241 | +10.0% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,692,375 | +7.2% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 687,465 | +13.2% |
