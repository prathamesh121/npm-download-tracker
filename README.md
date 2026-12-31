# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-30

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 72,785,900 | -16.0% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 70,105,959 | -15.0% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 68,731,770 | -16.6% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 48,086,126 | -14.5% |
| 5 | [react](https://www.npmjs.com/package/react) | 45,045,397 | -14.3% |
| 6 | [express](https://www.npmjs.com/package/express) | 32,102,145 | -16.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 21,418,913 | -18.5% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,257,432 | -18.7% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 10,708,270 | -18.1% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 4,143,078 | -14.9% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 4,073,744 | -14.3% |
| 12 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 3,983,096 | -15.9% |
| 13 | [vue](https://www.npmjs.com/package/vue) | 3,847,022 | -22.0% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,199,032 | -15.7% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,558,626 | -23.6% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,413,675 | -23.7% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,408,204 | -11.8% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,236,917 | -22.0% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 546,945 | -20.9% |
