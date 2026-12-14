# Fan Wang — Personal Website

A minimal Jekyll site for GitHub Pages: one home page (About, Research, Blog list) plus blog posts.

## Deploy

1. On GitHub, create a **public** repository named `<your-username>.github.io`.
2. In `_config.yml`, set `url` to `https://<your-username>.github.io`.
3. Push these files to the `main` branch:
   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
4. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
5. After a minute or two the site is live at `https://<your-username>.github.io`.

## Editing

| What | Where |
|---|---|
| Name, email, About, Research | `index.html` |
| Site title / description (for search engines) | `_config.yml` |
| Colors, fonts, spacing | `assets/css/style.css` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |

New post template:

```
---
layout: post
title: "Your Title"
---

Write in Markdown here.
```

An RSS feed is generated automatically at `/feed.xml`.

## Local preview (optional)

Requires Ruby.

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
