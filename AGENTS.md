# Working on nicolas.kruchten.com

## Build and publish

GitHub Pages builds the Jekyll source at the root of `master` using its legacy
builder. Pushing to `master` publishes the site. Commit source only. Leave
`_site/` and `vendor/` out of Git. To recheck the live settings, run
`gh api repos/{owner}/{repo}/pages --jq '{source,build_type,cname,status}'`.

From the repository root on Apple Silicon, use Homebrew Ruby 3.3
(`brew install ruby@3.3` if missing). The `github-pages` gem pins the local
stack to match Pages (Jekyll 3.10).

```sh
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle install                 # first setup or dependency changes
bundle exec jekyll serve       # http://127.0.0.1:4000/
```

Restart the server after editing `_config.yml`. For a one-off check run
`bundle exec jekyll build`. For post changes inspect the rendered permalink,
home or paginated listing, relevant tag pages and `rss.xml` in `_site/`.

## URLs and migrations

- `CNAME` maps this user site to `nicolas.kruchten.com`. Other
  `nicolaskruchten/REPO` Pages sites can appear at `/REPO/` on this domain.
  For example, `/semiology_of_graphics/` and its images live in a separate
  repo. Check production before treating a local 404 as a broken link.
- Keep existing slugs, legacy files and `content/wp-content/uploads/` intact.
  Posts use `/content/:year/:month/:title/`. If moving a page, preserve its
  old URL with a redirect. See `pivottable.html` for a standalone stub with
  `layout: redirect`, `exclude: true` and `dest`.
- Some posts intentionally redirect to work published elsewhere. Keep their
  title, tags, thumbnail and teaser for listings and RSS. The permalink uses
  `_layouts/redirect.html` (meta refresh, JavaScript and fallback link) and
  skips the normal post body. See `_posts/2020-12-15-semiology_of_graphics.md`.
- The page, post and tag layouts replace literal `http://nicolas.kruchten.com`
  with `site.url` in rendered HTML. HTTPS links stay absolute. Redirects and
  RSS skip this rewrite. Use absolute HTTPS URLs for external destinations
  and assets in RSS excerpts that need to work outside the site.

## New-post checklist

- [ ] Choose the publication date and a stable slug. Create
  `_posts/YYYY-MM-DD-slug.md` and check that `/content/YYYY/MM/slug/` is free.
- [ ] Set `title` and `layout: post`. For a teaser linking to work published
  elsewhere, use `layout: redirect` and set `dest` to the full URL.
- [ ] Put the primary tag first in `tags` to choose related posts. Check
  spelling against existing tag pages and add a page for each new tag.
- [ ] Write a standalone teaser followed by `<!-- more -->` on its own line.
- [ ] Save new images in `images/<slug>/`. Set `image` for the lead image
  or thumbnail. For video, supply both a thumbnail and the bare `youtube` ID.
- [ ] Add `github: owner/repo`, inline slide embeds after the teaser, or
  `mathjax: true` as needed. Check that lead media appears only once.
- [ ] Run `bundle exec jekyll serve` with the Ruby setup above. Check the
  permalink or redirect, listing thumbnail and excerpt, tag pages and RSS.
  Test links and embeds, including sibling Pages sites on the live domain.
- [ ] Review `git status --short` for missing assets or tag pages. When
  asked to publish, commit the source, push to `master` and verify the
  live permalink after GitHub Pages finishes building.

## Writing posts

Prefer `_posts/YYYY-MM-DD-lowercase-slug.md` (Kramdown). Older HTML posts
also work. Example for a talk, with optional media and code fields:

```yaml
---
layout: post
title: "Example talk"
tags: [Talks, Data Visualization]
image: /images/example-talk/thumbnail.jpg
youtube: "VIDEO_ID"
github: nicolaskruchten/example-talk
---
```

- Write a self-contained introduction, then put `<!-- more -->` on its own
  line. Home (10 posts per page), tag pages and RSS use the excerpt.
  Without the marker the entire body can appear in listings.
- The first tag controls the “More …” list. Match existing spelling and
  case. For a new tag create `tags/<TagWithoutSpaces>/index.md` with
  `layout: tag` and the exact display name in `tag_name`. See
  `tags/DataVisualization/index.md`.
- `index.html` and `_includes/body/tag.html` prefer a linked `image`, falling
  back to a YouTube player. `_includes/body/post.html` prefers the player,
  falling back to the image. Set both for video posts. Use the bare YouTube
  ID. Avoid duplicating the lead media in the body.
- `github` takes `owner/repo` and adds a code link below the post.
  Slides are embedded manually after the excerpt with an iframe inside
  `<div class="embed-container">`. See `_posts/2021-07-25-scipy2021.html`
  for all three features together. There is no active slides field.
- `mathjax: true` loads the legacy MathJax script for inline `@...@` math.
  Verify rendering in the browser when using it.

## Assets and theme

Group new post images under `images/<post-slug>/` using the filename slug
without the date. Use descriptive lowercase, hyphenated filenames such as
`thumbnail.jpg` and `matrix-detail.png`. Reference them as `/images/...`.
Reserve `img/` for theme assets (glyphicons and favicon). Avoid renaming
historical images just to apply the new convention.

This is a heavily customized version of `thedereck/gh-pages-blog`. Trace
from `_layouts/` through `_includes/body/` and `_includes/head.html` before
relying on a theme setting or removing it. For example, the head includes
hard-coded analytics even though `analytics.enabled` is false. Check the
rendered HTML when changing configuration.
