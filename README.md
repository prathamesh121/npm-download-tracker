# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-12

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 48,035,347 | +7.0% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 46,359,487 | +6.0% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 45,771,201 | +5.9% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 31,214,660 | +4.6% |
| 5 | [react](https://www.npmjs.com/package/react) | 29,073,156 | +4.2% |
| 6 | [express](https://www.npmjs.com/package/express) | 19,910,525 | +4.9% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 11,415,667 | +4.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 9,712,187 | +8.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,780,665 | +4.0% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,562,365 | +3.8% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 2,322,095 | +0.5% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 2,307,814 | +3.6% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,967,034 | -1.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,568,008 | +6.6% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,119,120 | -1.0% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 787,072 | +15.4% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 716,889 | -1.1% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 614,085 | +4.3% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 320,376 | +10.3% |
