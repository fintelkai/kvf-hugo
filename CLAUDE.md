# kvf-site — Hugo blog (*semantics etc.*)

Hugo source for the *semantics etc.* blog. Posts in `content/post/`, theme via `layouts/`, build with `hugo`.

## New posts

`content/post/<slug>.md`. The filename becomes the URL via `[permalinks] post = "/:slug/"` in `config.toml`.

Modern frontmatter — used by every post since 2021 — is just:

```
---
title: "Post Title"
date: 2026-06-03
draft: false
---
```

No `tags`, no `url`. Older posts (pre-2021) use a different shape with tag lists and explicit `url:` fields; don't copy that pattern for new posts.

Body is plain markdown; `markup.goldmark.renderer.unsafe = true` is on, so raw HTML works.

## Local preview

`hugo server` from this directory. Port 1313 is usually already in use by the `g-lifelist` Hugo server at `~/Documents/photoproject/g-lifelist/hugo/` — pass `--port 1314` to avoid the conflict.

## Pushing

Pushing follows the commit-and-push rule in `~/Documents/CLAUDE.md`: commit as you go, push once when Kai says the session is wrapping up. Every push triggers a Netlify rebuild.

It works from an agent shell: the HTTPS remote has a working credential helper, verified 2026-09-03 with a non-interactive push.

## Build artifacts

`/public/` and `.hugo_build.lock` are git-ignored (added 2026-06). Don't commit them.
