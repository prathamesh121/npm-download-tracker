# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-10

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 81,552,110 | +2.1% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 80,006,999 | +1.0% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 78,571,486 | +1.5% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 51,944,615 | +1.5% |
| 5 | [react](https://www.npmjs.com/package/react) | 48,331,345 | +1.5% |
| 6 | [express](https://www.npmjs.com/package/express) | 38,544,683 | +0.8% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,558,762 | +0.9% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,480,109 | +0.7% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,622,689 | -0.0% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,865,900 | +1.8% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,621,241 | -1.0% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,475,128 | -0.8% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,280,157 | -0.2% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,167,631 | +3.1% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 1,884,773 | +2.7% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,871,571 | +1.3% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,687,833 | +4.1% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,623,558 | +0.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 677,421 | +3.8% |
