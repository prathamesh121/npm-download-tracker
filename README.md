# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-15

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 91,769,849 | +16.8% |
| 2 | [typescript](https://www.npmjs.com/package/typescript) | 84,361,704 | +4.6% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 81,079,530 | +4.4% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 54,346,236 | +5.3% |
| 5 | [react](https://www.npmjs.com/package/react) | 50,194,482 | +4.4% |
| 6 | [express](https://www.npmjs.com/package/express) | 39,759,540 | +3.2% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 28,439,943 | +2.7% |
| 8 | [next](https://www.npmjs.com/package/next) | 16,111,511 | +4.5% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 14,176,570 | +3.2% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 5,127,722 | +2.9% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,865,283 | +5.2% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,715,692 | +4.7% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 4,439,385 | +5.8% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,272,356 | +6.6% |
| 15 | [koa](https://www.npmjs.com/package/koa) | 2,006,116 | +2.8% |
| 16 | [svelte](https://www.npmjs.com/package/svelte) | 1,993,769 | +2.7% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,727,982 | +11.6% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,647,526 | -4.0% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 662,940 | +2.6% |
