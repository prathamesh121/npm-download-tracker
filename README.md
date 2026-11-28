# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-11-27

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 58,215,571 | -17.6% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 57,006,934 | -16.4% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 55,719,844 | -15.8% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 36,980,303 | -13.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 34,451,168 | -16.9% |
| 6 | [express](https://www.npmjs.com/package/express) | 26,742,382 | -16.0% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 18,837,810 | -17.6% |
| 8 | [next](https://www.npmjs.com/package/next) | 11,022,559 | -22.9% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 9,668,805 | -17.5% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 3,613,522 | -11.7% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 3,235,431 | -16.1% |
| 12 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 3,181,925 | -16.9% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,085,813 | -13.2% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,628,175 | -9.7% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,357,672 | -14.1% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,273,918 | -16.3% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,215,809 | -9.2% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,137,783 | -13.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 499,478 | -6.5% |
