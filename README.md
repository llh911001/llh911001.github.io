# Linghao's Blog

Personal blog built with [Astro](https://astro.build/) and the [AstroPaper](https://github.com/satnaing/astro-paper) theme.

## Structure

- `src/content/posts/` — Blog posts in Markdown (served at `/posts/<slug>/`)
- `src/content/pages/` — Static pages (`about.md`)
- `public/images/` — Local images referenced by posts
- `astro-paper.config.ts` — Site metadata, features, and social links

## Local Development

```bash
pnpm install
pnpm dev       # start dev server
pnpm build     # run astro check, astro build, and Pagefind search index
pnpm preview   # preview built site in dist/
pnpm lint      # run ESLint
pnpm format:check
```

## Deployment

Pushes to `master` trigger `.github/workflows/deploy.yml`, which builds `./dist` (including the Pagefind index) and deploys to GitHub Pages.
