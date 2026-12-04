# ozgurbudak.github.io

Personal site of Özgür Budak — a static site built with [Astro](https://astro.build),
deployed to GitHub Pages on every push to `master`.

## Sections

- **Home** — a short bio and links.
- **Writing** — Markdown and MDX posts, with syntax highlighting, math, and
  interactive components.

## Develop

```sh
npm install
npm run dev      # local dev server
npm run build    # production build to ./dist
npm run preview  # serve the production build locally
```

## Writing a post

Create a file in `src/content/posts/` — `.md` for plain Markdown, `.mdx` for
anything interactive. Only the `title` and `pubDate` frontmatter fields are
required:

```md
---
title: Consensus, eventually
description: Notes from debugging a flaky Raft test
pubDate: 2026-12-04
tags: [distributed-systems]
---

Post body in Markdown. `$inline math$` and display math:

$$ e^{i\pi} + 1 = 0 $$

Code fences get Shiki syntax highlighting automatically.
```

In `.mdx` posts, custom components are available without imports:

```mdx
---
title: Interactive notes
pubDate: 2026-12-04
---

<Counter count={3} label="requests" />

<Callout>Something worth flagging.</Callout>

<Note variant="warn">And something to be careful about.</Note>
```

Set `draft: true` to keep a post out of production builds and the RSS feed.

## Deployment

Pushing to `master` triggers the GitHub Actions workflow in
`.github/workflows/deploy.yml`, which builds the site and publishes it to
GitHub Pages. No other steps required.
