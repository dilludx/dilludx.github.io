# dilludx.github.io

The public pages for **Codup Studio**, a private self-hosted publishing console
for one operator's YouTube, Instagram and Facebook channels.

Served by GitHub Pages from the repository root:

| Page | URL |
|---|---|
| Home | https://dilludx.github.io/ |
| Privacy policy | https://dilludx.github.io/privacy.html |
| Terms of use | https://dilludx.github.io/terms.html |

These URLs are what the Google OAuth consent screen links to. They are also the
proof of domain ownership for branding verification.

## Do not remove the verification tag

Every page's `<head>` contains:

```html
<meta name="google-site-verification" content="wJC6KyLk3k4TDzU_C5d3DqogocFh5um8PJi6Kq4Xf3s" />
```

That tag is how Google Search Console proves the site is ours. Delete it and the
`https://dilludx.github.io/` property loses verification, which breaks OAuth
branding review. It is safe to leave in place indefinitely.

## Editing

Edit the HTML, commit, push to `main`, and Pages republishes in about a minute.
There is no build step, no dependencies and no JavaScript — three static files
kept deliberately plain so Google can fetch and read them without executing
anything.

The app itself lives in the private `codupstudio` repository; these pages are its
only public surface.
