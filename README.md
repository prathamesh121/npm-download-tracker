# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-25

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 56,165,827 | -23.6% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 55,214,983 | -25.9% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 54,641,204 | -21.2% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 37,620,361 | -20.7% |
| 5 | [react](https://www.npmjs.com/package/react) | 35,254,697 | -19.6% |
| 6 | [express](https://www.npmjs.com/package/express) | 23,703,930 | -29.8% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 13,881,143 | -41.2% |
| 8 | [next](https://www.npmjs.com/package/next) | 11,818,854 | -15.6% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 6,923,234 | -41.9% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 3,126,190 | -20.6% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 3,080,448 | -31.6% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,886,373 | -24.6% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 2,536,572 | -36.6% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,927,007 | -10.2% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,434,588 | -19.5% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 948,702 | -44.1% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 817,406 | -39.8% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 691,621 | -51.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 438,041 | -27.4% |
