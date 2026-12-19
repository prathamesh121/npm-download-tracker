# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-18

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 74,533,095 | +1.8% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 73,528,031 | -1.5% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 69,311,236 | -4.0% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 47,463,489 | -0.9% |
| 5 | [react](https://www.npmjs.com/package/react) | 43,825,757 | -1.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 33,743,969 | -3.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 23,604,478 | -3.8% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,006,353 | -2.7% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 11,913,953 | -1.5% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,501,147 | +3.4% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 3,998,597 | -2.2% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 3,937,233 | -5.2% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,826,865 | -0.7% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,144,898 | +2.5% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,781,615 | +2.5% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,695,727 | +0.7% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,424,628 | -4.0% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,357,196 | -3.2% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 603,515 | +1.3% |
