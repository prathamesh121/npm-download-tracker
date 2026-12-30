# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-29

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 74,447,441 | -16.6% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 72,518,890 | -14.2% |
| 3 | [zod](https://www.npmjs.com/package/zod) | 70,531,636 | -16.6% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 49,245,255 | -15.0% |
| 5 | [react](https://www.npmjs.com/package/react) | 46,145,025 | -14.5% |
| 6 | [express](https://www.npmjs.com/package/express) | 32,853,860 | -17.7% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 21,999,424 | -19.4% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,965,012 | -16.6% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 11,058,401 | -21.1% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 4,144,669 | -17.8% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,129,084 | -16.1% |
| 12 | [fastify](https://www.npmjs.com/package/fastify) | 4,115,265 | -15.2% |
| 13 | [vue](https://www.npmjs.com/package/vue) | 4,040,572 | -21.7% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,251,520 | -16.3% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,663,125 | -21.0% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,492,773 | -25.8% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,384,594 | -17.5% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,294,352 | -22.1% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 584,980 | -19.2% |
