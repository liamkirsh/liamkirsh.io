# liamkirsh.dev

Personal website for Liam Kirsh. Built with Astro + Tailwind CSS. Deployed to Cloudflare Pages.

## Development

```
npm run dev      # start dev server at localhost:4321
npm run build    # build to dist/
npm run preview  # preview the production build locally
```

## Structure

```
src/
  components/     # Reusable Astro components
  content/blog/   # Markdown blog posts
  layouts/        # Page layouts (BlogPost.astro)
  pages/          # Routes: index, about, blog/
  styles/         # global.css (Tailwind imports)
  consts.ts       # SITE_TITLE, SITE_DESCRIPTION
astro.config.mjs  # Astro config: site URL, integrations
```

## Writing a new blog post

Create `src/content/blog/<slug>.md` with this frontmatter:

```yaml
---
title: "Post Title"
description: "One-sentence description for SEO and listings."
pubDate: YYYY-MM-DD
tags: ["tag1", "tag2"]
draft: false
---
```

Set `draft: true` to write without publishing. Drafts are excluded from the blog index, RSS feed, and sitemap.

## Deployment

- **Host:** Cloudflare Pages
- **Repo:** github.com/liamkirsh/liamkirsh.dev
- **Domain:** liamkirsh.dev (update `astro.config.mjs` `site` field once purchased)
- Deploys automatically on push to `main`
- Build command: `npm run build`, output: `dist/`
- Set `NODE_VERSION=22` env var in Cloudflare Pages settings

## Design

- Clean, minimal aesthetic — system font stack, no web fonts
- Accent color: `#2563eb` (defined in `global.css` `@theme`)
- Tailwind CSS 4 for styling; `@tailwindcss/typography` for prose
- Max content width: `max-w-2xl` (672px)
