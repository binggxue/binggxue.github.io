# Bing Xue's Blog

My personal blog — a place to share thoughts and practice writing in English.

Built with [Astro](https://astro.build) on top of the [AstroPaper](https://github.com/satnaing/astro-paper) theme, and deployed to GitHub Pages.

**Live site:** <https://binggxue.github.io/>

## Features

- Static site generation with Astro and MDX support
- Light / dark mode with a persisted theme preference
- Full-text search powered by [Pagefind](https://pagefind.app)
- Tags, archives, pagination, and a table of contents
- $\LaTeX$ math via `remark-math` + `rehype-katex`
- Callouts, syntax highlighting, and diff/highlight code annotations
- Dynamically generated Open Graph images with Satori
- RSS feed, sitemap, and `robots.txt`
- Self-hosted fonts (Pagella, EB Garamond, JetBrains Mono, Google Sans Code) so the site builds without external font CDNs

## Tech stack

| Area      | Choice                                     |
| --------- | ------------------------------------------ |
| Framework | Astro 7                                    |
| Styling   | Tailwind CSS 4 + `@tailwindcss/typography` |
| Content   | Astro content collections (Markdown / MDX) |
| Search    | Pagefind                                   |
| Tooling   | TypeScript, ESLint, Prettier               |
| Runtime   | Node.js >= 22.23.4, pnpm                   |

## Getting started

```bash
# install dependencies
pnpm install

# start the dev server at http://localhost:4321
pnpm dev

# type-check, build, and generate the search index
pnpm build

# preview the production build
pnpm preview
```

### Scripts

| Command             | Description                                                    |
| ------------------- | -------------------------------------------------------------- |
| `pnpm dev`          | Start the Astro dev server                                     |
| `pnpm build`        | Run `astro check`, build the site, then index it with Pagefind |
| `pnpm preview`      | Serve the built output locally                                 |
| `pnpm sync`         | Generate Astro types for content collections                   |
| `pnpm lint`         | Lint with ESLint                                               |
| `pnpm format`       | Format all files with Prettier                                 |
| `pnpm format:check` | Verify formatting without writing changes                      |

## Writing a post

Add a Markdown or MDX file to `src/content/posts/`. Files starting with `_` are ignored.

```markdown
---
title: My First Blog Post
description: This is my first blog post.
pubDatetime: 2026-11-24T11:32:11.000Z
modDatetime:
author: Bing Xue
featured: false
draft: false
tags:
  - blog
---

Content goes here.
```

Frontmatter fields:

| Field          | Required | Notes                                    |
| -------------- | -------- | ---------------------------------------- |
| `title`        | yes      | Post title                               |
| `description`  | yes      | Used for SEO and post cards              |
| `pubDatetime`  | yes      | Publication date                         |
| `modDatetime`  | no       | Last modified date                       |
| `author`       | no       | Defaults to the site author              |
| `tags`         | no       | Defaults to `["others"]`                 |
| `featured`     | no       | Highlight the post on the home page      |
| `draft`        | no       | Drafts are excluded from the build       |
| `ogImage`      | no       | Custom social image (local image or URL) |
| `canonicalURL` | no       | Canonical link for cross-posted content  |
| `hideToc`      | no       | Hide the table of contents               |
| `timezone`     | no       | Override the site timezone for this post |

Standalone pages (such as the About page) live in `src/content/pages/`.

## Configuration

Site-wide settings live in [`astro-paper.config.ts`](./astro-paper.config.ts): URL, title, description, author, language, timezone, pagination, feature toggles, social links, and share links.

Build-level settings — integrations, Markdown plugins, Shiki themes, fonts, and environment variables — live in [`astro.config.ts`](./astro.config.ts).

## Project structure

```text
.
├── .github/workflows/     # CI (lint, format, build) and GitHub Pages deploy
├── public/                # Static assets, including the generated Pagefind index
├── src/
│   ├── assets/            # Fonts, icons, and images
│   ├── components/        # Astro UI components
│   ├── content/
│   │   ├── pages/         # Standalone pages (about, ...)
│   │   └── posts/         # Blog posts
│   ├── custom/            # Head / BodyEnd / PostEnd injection points
│   ├── i18n/              # UI strings and date formatting
│   ├── layouts/           # Page layouts
│   ├── pages/             # Routes (index, posts, tags, archives, rss, og)
│   ├── styles/            # Global, theme, and typography CSS
│   ├── types/             # Config types
│   └── utils/             # Helpers and rehype/remark plugins
├── astro-paper.config.ts  # Site configuration
├── astro.config.ts        # Astro configuration
└── package.json
```

## Deployment

Pushing to `main` triggers [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml), which builds the site with `withastro/action` and publishes it to GitHub Pages.

Pull requests run [`.github/workflows/ci.yml`](./.github/workflows/ci.yml): install with a frozen lockfile, lint, check formatting, and build.

### Docker

```bash
# build and serve the static site with nginx
docker build -t binggxue-blog .
docker run --rm -p 8080:80 binggxue-blog

# or run the dev server with compose
docker compose up
```

## License

Released under the [MIT License](./LICENSE).

The theme is [AstroPaper](https://github.com/satnaing/astro-paper) by [Sat Naing](https://github.com/satnaing), also MIT licensed. Post content is © Bing Xue.
