# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-14

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 85,834,083 | +13.5% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 80,530,671 | +3.0% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 77,116,314 | +3.5% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 52,083,100 | +3.8% |
| 5 | [react](https://www.npmjs.com/package/react) | 48,417,102 | +3.7% |
| 6 | [express](https://www.npmjs.com/package/express) | 37,388,859 | +1.9% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 26,809,934 | +2.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,682,348 | +4.6% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,281,952 | +1.3% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,813,671 | -1.2% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,623,472 | +3.6% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,442,958 | +2.0% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,178,129 | +2.4% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,298,692 | +6.0% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 1,902,735 | +5.1% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,852,494 | +1.8% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,632,587 | +3.2% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,558,829 | -3.9% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 639,024 | -2.9% |
