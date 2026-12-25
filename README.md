# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-24

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 70,490,092 | -13.8% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 68,229,351 | -24.8% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 67,878,715 | -11.6% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 46,755,244 | -11.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 43,493,988 | -10.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 30,719,021 | -18.6% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 20,515,079 | -24.6% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,612,743 | -5.6% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 9,906,567 | -26.2% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 4,019,727 | -9.0% |
| 11 | [vue](https://www.npmjs.com/package/vue) | 3,895,665 | -22.4% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 3,816,179 | -12.8% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 3,647,938 | -21.3% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,231,275 | +1.9% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,644,584 | -15.3% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,432,740 | -26.0% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,257,623 | -18.6% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,082,390 | -34.8% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 538,854 | -23.1% |
