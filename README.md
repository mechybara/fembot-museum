# CHASSIS

CHASSIS — The Almost Human Fembot Museum is an interactive museum of artificial femininity in American and Japanese media. It includes fourteen researched exhibits, a cinematic entrance, a searchable and filterable gallery, exhibit pages, a timeline, two-character comparison, spoiler protection, and locally saved favorites.

This repository is the source for a static site. The live payload is the `public/` directory. There is no application backend, account system, database, or paid API.

Live site: https://chassis-the-fembot-museum.netlify.app/

Created by [mechybara](https://x.com/mechybara). Source: [github.com/mechybara/fembot-museum](https://github.com/mechybara/fembot-museum).

## Preview locally

No dependencies or build step are needed. Serve the files in `public/` over HTTP; opening `public/index.html` as a `file://` URL will not load the catalog, because the collection is fetched from JSON.

With Node.js 18 or newer:

```sh
npm run dev
```

Or run `node server.mjs` directly. Then open **http://localhost:4173**. To choose another port: `PORT=8080 node server.mjs`.

`server.mjs` is a local preview server only. It binds to localhost and is not used by Netlify.

If Node is unavailable, serve the static files with Python:

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory public
```

## Deploy on Netlify

Publish the `public/` directory. No build command is required, and no Node server should be started.

`netlify.toml` sets:

```toml
[build]
  publish = "public"
```

Do not publish the repository root. Research notes, local preview tooling, and other non-site files stay outside `public/`.

## Edit

- `public/data/exhibits.json` — character content, dates, classifications, sources, adaptation notes, and spoiler-safe fields.
- `public/data/changelog.json` — release history and the site-wide last-updated date.
- `public/assets/assets.json` — image source URLs, attribution, rights records, captions, and display settings.
- `public/app.js` — routes, gallery, filters, timeline, comparison, spoiler toggle, favorites, and image fallbacks.
- `public/style.css` — responsive visual system and reduced-motion support.
- `public/index.html` — document shell, navigation, and footer credits.
- `research/` — research snapshots and entrance-art provenance.

All character images are local editorial references and remain copyrighted by their respective owners. Credits do not constitute an open license. The original AI-generated entrance sculpture is labeled and is never presented as a franchise still. The Boska font license is in `public/assets/fonts/FFL.txt`.

The MIT `LICENSE` covers the original museum software. It does not relicense copyrighted character images or the bundled font.

## Behavior

- Hash routes work with the Back and Forward buttons and direct links.
- Favorites (`chassis:favorites`) and spoiler preference (`chassis:spoilers`) use localStorage.
- Hidden-identity entries conceal classification, mechanical traits, and revealing commentary until spoilers are enabled.
- Comparison allows two different exhibits.
- Responsive layouts support phone, tablet, and desktop widths.
- No analytics, remote fonts, or remote runtime assets are required.

## Check

```sh
npm run check
```

The check validates the 14-entry catalog, balanced origins, unique IDs, required fields, source links, spoiler-safe alternatives, and local image paths.
