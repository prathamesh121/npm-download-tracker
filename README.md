# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-11

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 74,676,158 | +1.2% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 73,207,776 | +0.7% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 72,177,088 | +1.0% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 47,872,436 | +1.2% |
| 5 | [react](https://www.npmjs.com/package/react) | 44,444,129 | +1.0% |
| 6 | [express](https://www.npmjs.com/package/express) | 34,851,274 | +0.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 24,533,638 | +0.4% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,401,768 | +1.3% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 12,091,788 | -1.1% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,355,111 | -0.7% |
| 11 | [prisma](https://www.npmjs.com/package/prisma) | 4,155,072 | +2.1% |
| 12 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,088,300 | -0.3% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,854,941 | +0.2% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,093,031 | +3.2% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,737,669 | -2.5% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,684,397 | +3.3% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,484,225 | +0.8% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,402,042 | -3.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 595,479 | +2.7% |
