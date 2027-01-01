# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-31

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 62,260,826 | -11.7% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 60,511,154 | -10.9% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 59,533,258 | -12.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 41,233,763 | -11.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 38,951,487 | -10.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 27,082,090 | -11.8% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 17,399,651 | -15.2% |
| 8 | [next](https://www.npmjs.com/package/next) | 12,342,756 | -15.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 8,731,311 | -11.9% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 3,449,030 | -14.2% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 3,401,454 | -10.9% |
| 12 | [vue](https://www.npmjs.com/package/vue) | 3,197,105 | -17.9% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 3,137,712 | -14.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,984,675 | -11.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,428,878 | -13.1% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,164,577 | -18.7% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,079,852 | -14.1% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 965,537 | -10.8% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 426,898 | -20.8% |
