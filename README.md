# Overton (concept prototype)

A design and positioning prototype for **Overton**, a concept brand for a
tech-forward, media-first real estate brokerage in Northern Michigan (Traverse
City). Everything here is a static prototype for concept review, not a live
business.

**Tagline:** Real estate, outside the frame.

## Pages
- `/` home (consumer)
- `/pitch` internal leadership pitch deck
- `/search` IDX search concept
- `/brand/` brand fundamentals sheet
- `/brand/emails/recruiting` and `/brand/emails/property-release` email templates

## Hosting
Plain static site. No build step, no framework, no dependencies to install. On
Netlify the publish directory is the repository root (set in `netlify.toml`).
Clean URLs and directory indexes work by default. The only external dependency
is Google Fonts, loaded from the public CDN.

To preview locally, serve the folder with any static server, for example:

```
python3 -m http.server 8080
```

then open http://localhost:8080/ (use the `.html` paths locally, e.g.
`/pitch.html`).

## Note
This is a concept mock. It features real agents reimagined as Overton with
placeholder contact details. `robots.txt` disables search indexing by default;
delete it to allow indexing.
