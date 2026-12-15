# npm Download Tracker

Daily download counts for popular JavaScript frameworks, servers, build tools and libraries, from the [npm downloads API](https://github.com/npm/registry/blob/main/docs/download-counts.md). Every day adds a row to [`data/downloads.csv`](data/downloads.csv), so you can see how the ecosystem shifts over time.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Downloads on 2026-12-13

| # | Package | Downloads | vs last week |
|---|---|---|---|
| 1 | [zod](https://www.npmjs.com/package/zod) | 45,803,550 | +2.1% |
| 2 | [esbuild](https://www.npmjs.com/package/esbuild) | 44,512,853 | +3.1% |
| 3 | [typescript](https://www.npmjs.com/package/typescript) | 44,030,984 | +3.2% |
| 4 | [vite](https://www.npmjs.com/package/vite) | 30,471,100 | +2.9% |
| 5 | [react](https://www.npmjs.com/package/react) | 28,460,198 | +3.6% |
| 6 | [express](https://www.npmjs.com/package/express) | 19,169,502 | +2.1% |
| 7 | [axios](https://www.npmjs.com/package/axios) | 11,034,921 | +1.9% |
| 8 | [next](https://www.npmjs.com/package/next) | 9,119,829 | +4.0% |
| 9 | [webpack](https://www.npmjs.com/package/webpack) | 5,604,175 | +3.0% |
| 10 | [prisma](https://www.npmjs.com/package/prisma) | 2,443,474 | -0.6% |
| 11 | [fastify](https://www.npmjs.com/package/fastify) | 2,307,169 | +3.4% |
| 12 | [vue](https://www.npmjs.com/package/vue) | 2,202,687 | -4.3% |
| 13 | [@nestjs/core](https://www.npmjs.com/package/@nestjs/core) | 1,962,747 | -2.2% |
| 14 | [astro](https://www.npmjs.com/package/astro) | 1,507,664 | -0.3% |
| 15 | [svelte](https://www.npmjs.com/package/svelte) | 1,023,046 | -2.6% |
| 16 | [koa](https://www.npmjs.com/package/koa) | 762,093 | +9.5% |
| 17 | [mongoose](https://www.npmjs.com/package/mongoose) | 701,082 | -8.1% |
| 18 | [@angular/core](https://www.npmjs.com/package/@angular/core) | 615,373 | +8.3% |
| 19 | [nuxt](https://www.npmjs.com/package/nuxt) | 298,342 | -4.2% |
