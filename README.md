# website-content

The blog and news posts of the SinEnergy Technologies website. The site reads this repository when it is built
(`sinenergy-technologies/sinenergy-website`); nothing here is code.

All rights reserved: the texts belong to SinEnergy Technologies SUARL. The repository is public so the site can read it
without a key; it is not an open licence.

## Write a post

One folder per post under `posts/`, named with the post's slug (lowercase words and hyphens, e.g. `new-website`). Inside,
one Markdown file per language: `fr.md`, `ar.md`, `en.md`. A language without its file simply does not show the post.

```
posts/
  new-website/
    fr.md
    ar.md
    en.md
```

Each file starts with this front matter:

```markdown
---
title: Le nouveau site est en ligne
summary: One or two sentences shown in the list of posts.
type: news            # news or blog
date: 2026-12-21      # publication date, YYYY-MM-DD
draft: true           # true: shown only on the preview site, with a "Draft" badge
---

The text of the post, in Markdown.
```

Rules (the site's build refuses a post that breaks them):
- **Languages:** French, Arabic in Tunisian Derja, English. External text is Arabic first, then French.
- **No raw HTML:** plain Markdown only (headings, paragraphs, lists, links, bold, italic, quotes).
- **Facts about other companies:** every one links to the public page it comes from and says when it was read, e.g.
  "(their site, read on 2026-11-13)". Be fair and respectful; never claim what SinEnergy cannot prove.
- **No prices, dates or promises for SinEnergy's products:** they are concepts; say "planned", not "available".
- **Tone:** simple and practical, a hint of energy, no jargon.

## Publish

- A post with `draft: true` appears only on the preview site (preview.sinenergy-technologies.com).
- Set `draft: false` and merge into `main`: the post appears on the public site at its next build.
