# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-22

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 89,245,262 | +5.8% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 84,556,080 | -7.9% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 84,494,294 | +4.2% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 57,925,237 | +6.6% |
| 5 | [react](https://www.npmjs.com/package/react) | 53,963,229 | +7.5% |
| 6 | [express](https://www.npmjs.com/package/express) | 39,911,471 | +0.4% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,300,050 | -4.0% |
| 8 | [next](https://www.npmjs.com/package/next) | 17,952,804 | +11.4% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 14,013,110 | -1.2% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 5,163,016 | +0.7% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 5,040,493 | +6.9% |
| 12 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,919,015 | +1.1% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,850,500 | +9.3% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,690,722 | +18.4% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 2,103,922 | +5.5% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 2,011,825 | +0.3% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,678,355 | +1.9% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,660,799 | -3.9% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 724,013 | +9.2% |
