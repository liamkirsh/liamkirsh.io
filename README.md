# liamkirsh.dev

Source code for [liamkirsh.dev](https://liamkirsh.dev) — my personal website and blog.

Built with [Astro](https://astro.build/) and [Tailwind CSS](https://tailwindcss.com/), deployed to [Cloudflare Pages](https://pages.cloudflare.com/).

## Development

```sh
npm install
npm run dev       # start dev server at localhost:4321
npm run build     # build to dist/
npm run preview   # preview production build locally
```

## Writing a post

Add a Markdown file to `src/content/blog/`:

```yaml
---
title: "Post Title"
description: "One-sentence description."
pubDate: YYYY-MM-DD
tags: ["tag"]
draft: false
---
```
