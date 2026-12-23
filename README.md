# Pages Starter

A minimal, dependency-free static site starter — plain HTML, CSS and JavaScript.
No framework, no build step. Deploys as a static Pages site in one command.

## What's inside

```
index.html   Landing page (hero, features, quick start)
styles.css   Design tokens + light/dark theme + responsive layout
app.js       Theme toggle (localStorage) and footer year
```

## Preview locally

Any static file server works:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

Or simply open `index.html` in a browser.

## Deploy

The site is a static Pages artifact: `index.html` at the project root, with
`styles.css`, `app.js` and other assets next to it.

```bash
coze-dev deploy --application-type pages --yes
```

The first deploy creates a `.coze` file in the project root that binds the
folder to its Pages app; keep it in the project so later deploys reuse the same
app.

Any other static host works too (GitHub Pages, Netlify, Cloudflare Pages,
object storage) — just serve the folder as-is.

## Make it yours

- Edit the copy in `index.html`.
- Change the accent color via `--accent` in `styles.css` (`:root` and
  `[data-theme="dark"]`).
- Add pages by creating more `.html` files and linking them from the nav.
- Add assets in a `static/` or `assets/` folder and reference them relatively.

## License

MIT
