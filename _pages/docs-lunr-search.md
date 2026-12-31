---
title: How the search works
description: Notes on the search box on this site -- what it looks at, how it matches words, and the query tricks it understands.
permalink: /docs-lunr-search/
sitemap: false
---

Notes on the search box in the top nav. Written down so I can find it again when a search comes back empty and I can't remember why.

The search runs entirely in your browser using [Lunr](https://lunrjs.com) 2.3.9. There is no server. Nothing loads until you use the box, then the browser fetches the index once and caches it.

### What gets searched

- Blog posts only, about 2,000 of them. Pages like About and Pictures are not in the index, and neither are the old standalone bits of the site.
- The title of each post, and the first 500 words of the body. Anything past word 500 is not searchable.
- A match in the title counts ten times as much as a match in the body.
- The text of a link is searched, the address it points to is not.
- Tags and categories are not searched. Use the [tags](/tags.html) and [topics](/topics.html) pages for those.

### How words are matched

Search matches whole words. A word is whatever sits between spaces or hyphens, so a domain name or a filename is one word, dots and all.

- `berg` finds nothing. The post is titled "berg.com", which is stored as the single word `berg.com`.
- `broad` does not find "broadband".
- Capitals don't matter.
- Word endings are trimmed, so `fish`, `fishing` and `fished` all find the same posts.
- Very common words (the, and, of...) are ignored.
- Two words means either word. `matt webb` finds posts with "matt" or "webb", best matches first.

### Query tricks

All of these can be typed straight into the box.

| Type this | What it does |
|---|---|
| `berg*` | Words starting with "berg" |
| `*berg` | Words ending in "berg" |
| `*berg*` | "berg" anywhere inside a word |
| `+matt +webb` | Must contain both words |
| `webb -dixons` | Contains "webb" but not "dixons" |
| `title:donkey` | Look in titles only |
| `body:donkey` | Look in the body text only |
| `webbb~1` | Allow one typo |
| `donkey^10 edge` | Either word, but "donkey" counts for more |
{: .table .table-sm}

So if a search comes back empty, the first thing to try is the same word with a `*` on the end.

### Keeping it up to date

GitHub Pages only runs Jekyll, so the index is built on my machine and committed like any other file. After adding or editing posts:

    ./.refactor-baseline/maintain.sh

That rebuilds `assets/search/lunr-index.json` and `assets/search/lunr-docs.json`. If I forget, nothing breaks. A new post just isn't findable until the next run.

### Things I might change one day

- Add the `*` automatically, so partial words work without having to know the trick.
- Split words at dots and slashes as well, so "berg.com" can be found as "berg".
- Index the tags.
