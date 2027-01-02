# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2027-01-01

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 52,234,060 | -7.0% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 51,519,684 | -5.7% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 50,441,495 | -8.6% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 36,164,379 | -3.9% |
| 5 | [react](https://www.npmjs.com/package/react) | 33,834,160 | -4.0% |
| 6 | [express](https://www.npmjs.com/package/express) | 21,549,067 | -9.1% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 12,411,304 | -10.6% |
| 8 | [next](https://www.npmjs.com/package/next) | 10,892,462 | -7.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 6,374,995 | -7.9% |
| 10 | [fastify](https://www.npmjs.com/package/fastify) | 2,895,371 | +0.3% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 2,772,603 | -11.3% |
| 12 | [vue](https://www.npmjs.com/package/vue) | 2,542,975 | -17.4% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 2,211,858 | -12.8% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,831,507 | -5.0% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,253,934 | -12.6% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 798,285 | -15.9% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 735,486 | -10.0% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 689,041 | -0.4% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 358,929 | -18.1% |
