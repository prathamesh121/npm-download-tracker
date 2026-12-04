# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-03

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 79,901,313 | +10.8% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 79,205,167 | +5.6% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 77,415,690 | +10.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 51,171,832 | +11.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 47,594,119 | +10.5% |
| 6 | [express](https://www.npmjs.com/package/express) | 38,227,669 | +11.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 27,324,016 | +8.4% |
| 8 | [next](https://www.npmjs.com/package/next) | 15,379,525 | +12.1% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 13,624,248 | +6.3% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,779,793 | +4.6% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,667,252 | +9.3% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,512,376 | +12.4% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,290,808 | +10.5% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,103,412 | +7.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,847,269 | +10.8% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,835,494 | +7.6% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,621,552 | +8.8% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,615,070 | +8.5% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 652,411 | +7.6% |
