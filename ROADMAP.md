# Roadmap

Ideas, todos, and things I want to write about. Some of this may eventually become a public page on the site.

---

## Launch checklist

- [ ] **Choose and purchase a domain**
  - `liamkirsh.io` — ~$35-40/yr (currently configured in `astro.config.mjs`)
  - `liamkirsh.com` — ~$10-12/yr, most recognizable
  - `liamkirsh.dev` — ~$10-12/yr, signals technical background
  - Purchase through Cloudflare Registrar (at-cost pricing, integrates directly with Pages)

- [ ] **Connect to Cloudflare Pages**
  - Workers & Pages > Create > Pages > Connect to Git
  - Repo: `liamkirsh/liamkirsh.io`
  - Build command: `npm run build`
  - Output directory: `dist`
  - Environment variable: `NODE_VERSION=22`

- [ ] **Add custom domain in Cloudflare Pages**
  - Pages project > Custom domains > add purchased domain
  - Cloudflare auto-configures DNS if domain is also on Cloudflare

- [ ] **Set up email forwarding**
  - Cloudflare Email Routing (free) can forward `liam@liamkirsh.io` to your personal inbox
  - Update the email in `src/pages/about.astro` once set up

- [ ] **Fill in About page content**
  - Replace placeholder text in `src/pages/about.astro`
  - Location, current role, background, interests, real social links

---

## Site enhancements

- [ ] Add an OG image (`public/og-default.png`) for social sharing previews
- [ ] Add a custom 404 page (`src/pages/404.astro`)
- [ ] Consider adding a `/now` page (what I'm currently working on / thinking about)
- [ ] Consider displaying this roadmap publicly at `/roadmap`
- [ ] Dark mode support (Tailwind's `dark:` variants + `prefers-color-scheme`)
- [ ] Search across posts
- [ ] Tag index page (`/blog/tags/[tag]`)
- [ ] Reading time estimate on blog posts
- [ ] Previous/next post navigation on blog post pages

---

## Article ideas

> Add ideas here as they come. No commitment to publish — just a place to capture them.

- [ ] How this site is built (Astro + Cloudflare Pages setup walkthrough)
- [ ] ...

---

## Longer-term

- [ ] Analytics — Cloudflare Web Analytics (free, privacy-friendly, no cookies)
- [ ] Newsletter — consider a simple email list (Buttondown is $0 for <100 subscribers)
- [ ] Projects/portfolio section to showcase work
- [ ] Comments or reactions on posts (giscus uses GitHub Discussions — free, no tracking)
