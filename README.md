# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-19

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 44,544,218 | -2.7% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 44,085,995 | -4.9% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 43,705,093 | -9.0% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 30,650,993 | -1.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 28,376,344 | -2.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 18,969,170 | -4.7% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 10,835,923 | -5.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 9,209,304 | -5.2% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,786,848 | +0.1% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 2,488,903 | +7.2% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 2,354,515 | -8.1% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,223,453 | -3.7% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,894,104 | -3.7% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,487,594 | -5.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,112,625 | -0.6% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 764,501 | -2.9% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 687,196 | -4.1% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 614,798 | +0.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 311,779 | -2.7% |
