# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-11-30

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 72,626,294 | +1.7% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 72,211,725 | -2.1% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 70,568,944 | +1.9% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 46,618,244 | +3.4% |
| 5 | [react](https://www.npmjs.com/package/react) | 43,324,830 | +0.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 34,479,712 | +3.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 25,136,693 | +2.3% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,085,951 | -5.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 12,895,243 | +2.0% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,526,741 | +3.9% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,220,086 | -0.1% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,101,004 | -2.0% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,958,637 | +2.5% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,038,713 | +3.0% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,682,265 | -0.7% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,681,606 | -1.0% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,545,573 | +4.2% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,533,442 | +3.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 636,290 | +9.3% |
