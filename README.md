# goncalorazevedo.com

Personal blog, built with [Astro](https://astro.build) on the
[Fuwari](https://github.com/saicaca/fuwari) template and deployed to GitHub Pages.

## Develop

Requires Node 22+ and pnpm (version pinned in `package.json`; `corepack enable pnpm` sets it up).

```sh
pnpm install
pnpm dev                 # http://localhost:4321, live reload
pnpm build && pnpm preview   # production build (includes the Pagefind search index)
```

## Writing

```sh
pnpm new-post my-post    # creates src/content/posts/my-post.md as a draft
```

Front matter:

```yaml
---
title: "Post title"
published: 2026-12-02
draft: true              # hidden from the site until set to false
description: ""          # optional; the first paragraph is used otherwise
tags: ["python"]
category: "Solving C10K" # posts in a series share a category
---
```

The URL is `/posts/<file-name>/`. The About page is `src/content/spec/about.md`.
Site title, profile, links and colours live in `src/config.ts`.

## Deploy

Pushing to `master` runs `.github/workflows/pages.yml`, which builds the site with
`withastro/action` and publishes it to GitHub Pages.

## License

The site code is derived from Fuwari, MIT licensed — see `LICENSE.fuwari`.
Post content in `src/content/` is © Gonçalo Azevedo.
