# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-04

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [typescript](https://www.npmjs.com/package/typescript) | 73,759,457 | +15.8% |
| 2 | [zod](https://www.npmjs.com/package/zod) | 72,683,803 | +10.3% |
| 3 | [esbuild](https://www.npmjs.com/package/esbuild) | 71,437,257 | +15.7% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 47,288,492 | +15.6% |
| 5 | [react](https://www.npmjs.com/package/react) | 44,007,005 | +14.8% |
| 6 | [express](https://www.npmjs.com/package/express) | 34,781,392 | +15.6% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 24,440,567 | +12.1% |
| 8 | [next](https://www.npmjs.com/package/next) | 14,219,681 | +15.8% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 12,223,039 | +10.2% |
| 10 | [vue](https://www.npmjs.com/package/vue) | 4,383,759 | +7.3% |
| 11 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 4,102,360 | +10.7% |
| 12 | [prisma](https://www.npmjs.com/package/prisma) | 4,069,486 | +13.0% |
| 13 | [fastify](https://www.npmjs.com/package/fastify) | 3,847,305 | +10.5% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 2,027,161 | +14.1% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,783,014 | +22.7% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 1,630,716 | +11.9% |
| 17 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 1,472,318 | +8.8% |
| 18 | [mongoose](https://www.npmjs.com/package/mongoose) | 1,453,636 | +8.2% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 579,583 | +1.8% |
