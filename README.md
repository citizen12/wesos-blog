# WesOS

A simple, low-maintenance blog built with [Eleventy](https://www.11ty.dev/).
Posts are plain Markdown files rendered to static HTML — no database, no
server to maintain.

## Getting started

```sh
npm install      # one-time
npm start        # dev server with live reload at http://localhost:8080
npm run build    # build the static site into _site/
```

## Writing a post

Create a Markdown file in `src/posts/`, for example `src/posts/my-post.md`:

```markdown
---
title: My Post
date: 2026-07-10
---

Write your post here in Markdown.
```

The title, date, and layout are handled automatically. Newest posts
appear first on the homepage.

## Project layout

```
src/
  _data/site.json    Site-wide settings (title, author, URL, …)
  _includes/         Page layouts (base + post templates)
  posts/             Your blog posts (Markdown)
  css/style.css      Styles
  index.njk          Homepage / post list
  about.md           About page
  feed.njk           Atom/RSS feed
.eleventy.js         Eleventy config
```

## Deploying

Run `npm run build` and publish the `_site/` folder to any static host
(GitHub Pages, Netlify, Cloudflare Pages, etc.). Update `url` in
`src/_data/site.json` so the RSS feed uses your real domain.
