# CHASSIS

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Visitors exploring familiar artificial women from American and Japanese film, television, anime, manga, and games. They may arrive through a character, a franchise, or the wider theme of artificial femininity.

Working audience assumption, inferred from the original museum brief: science-fiction and anime/game fans, including visitors interested in the cultural meaning of constructed bodies. No narrower demographic or traffic claims have been established.

## Product Purpose

An interactive web museum about artificial femininity, mechanical identity, and the moment a human appearance reveals machinery. Visitors should discover characters, understand their construction and narrative significance, trace their histories, compare two exhibits, and save a personal collection.

The user prioritizes a smaller, beautifully finished museum over an incomplete catalog. Success means an engaging visitor journey supported by accurate, sourced content and working interactions.

## Positioning

A curated exhibition, rather than an exhaustive character database. Each exhibit combines a concise curator’s interpretation, distinctive mechanical traits, cultural significance, and references. Androids, cyborgs, and adjacent synthetic beings receive distinct labels. Adaptations and changes of embodiment are identified precisely.

## Operating Context

- An independent, unofficial museum browsed on desktop and mobile.
- A static local preview is served at `http://localhost:4173` using `npm run dev`; Python static serving is an alternative documented in README.md.
- The app uses hash routes for the entrance, collection, exhibits, timeline, comparison, favorites, curatorial approach, and changelog.
- The `public/` directory is the complete deployment payload for a static host such as Netlify. No build step is required.
- Favorites and spoiler preferences remain in the visitor’s browser through localStorage; there is no account system.
- Public deployment has not been confirmed in this conversation. The user has requested a single version 1.0 changelog while preparing the initial release.

## Capabilities and Constraints

- Preserve the inviting entrance and “Begin the exhibition” action.
- Preserve searchable exhibits and filters for media origin, debut era, medium, and synthetic type.
- Preserve exhibit detail pages with imagery, curator notes, mechanical traits, cultural significance, incarnation notes, and concise source links.
- Preserve the chronological timeline and comparison of two different characters.
- Preserve locally saved favorites and a spoiler toggle. Identity-sensitive entries conceal classification, traits, and revealing commentary until spoilers are enabled; type filters exclude those concealed identities.
- Preserve the changelog and a shared last-updated date, stored in editable data.
- No accounts, paid APIs, application backend, or analytics services are required for the first version.
- Keep character content in `public/data/exhibits.json`, update history in `public/data/changelog.json`, and image attribution in `public/assets/assets.json`.
- The intended catalog size is 12–16 recognizable characters, balanced across American and Japanese media. The current catalog has fourteen entries, seven in each origin group; international production partners are stated separately.
- Origin describes the work’s creative or production context, not fictional nationality. Dates distinguish original debuts, adaptations, and the incarnation or image on display.
- The user’s selection constraint is adult, humanoid-ish characters. Android 18’s adult Dragon Ball Super incarnation, Rommie, and AIDA are approved replacements for Chii, EVE, and M3GAN.
- Adult presentation and elapsed time since a synthetic body’s construction are different facts. Do not invent numerical ages. The remaining eleven entries still require an age/incarnation review before claiming that the entire catalog satisfies the adult-only constraint.
- Use character imagery from identified sources, retain attribution, and provide designed fallbacks when unavailable. Generated exhibition art must be identified as generated and never presented as an official character still.
- Upload only `public/`. Private reference notes, research drafts, screenshots, local paths, and development configuration stay outside the public deployment payload.

## Brand Commitments

- Museum name: CHASSIS.
- Subtitle, exactly: “The Almost Human Fembot Museum”.
- Tone: cinematic, intriguing, and knowledgeable.
- Subject: artificial femininity, mechanical identity, and constructed human appearance, treated as a curated exhibition.
- Footer credit: “by mechybara”, linking to `https://x.com/mechybara`, plus a GitHub link to `https://github.com/mechybara/fembot-museum`.
- The user has authorized reasonable creative decisions and autonomous implementation without routine clarification questions.
- The design-taste-frontend redesign uses monumental Boska display type, porcelain and graphite colours, an uneven home-page image band, and a selectable first encounter. Catalog copy and controls retain the system sans-serif; all fonts and media are served locally.

## Evidence on Hand

- `public/data/exhibits.json`: active researched catalog, classifications, adaptation distinctions, source links, and separate spoiler information.
- `public/assets/assets.json`: exact image source URLs, attribution, dimensions, captions, and rights records. Credits do not establish an open license or unrestricted reuse permission.
- `public/assets/`: local character reference images and original entrance artwork.
- `public/data/changelog.json`: the single initial version 1.0 record and last-updated date.
- `research/`: source research, retired exhibit and image records, and entrance-art provenance. Historical records do not override the active catalog or later user corrections.
- `qa/TEST-REPORT.md` and screenshots: previous browser interaction and responsive-layout verification; these are historical evidence, not confirmation of later code changes.
- `README.md`, `package.json`, and `server.mjs`: existing static stack, run instructions, and deployment boundaries.
- No visitor analytics, testimonials, usage counts, audience research, or public deployment URL have been established. Do not fabricate them.

## Product Principles

1. Accuracy supports the experience: distinguish construction, origin, adaptation, and age context instead of collapsing them into a single category.
2. Let visitors choose how deeply to explore and when to reveal story-sensitive information.
3. Make a focused exhibition feel complete through meaningful interpretation and reliable interactions.
4. Keep the museum easy to run and host, with editable content and browser-local personalization.
5. Protect source provenance and deployment boundaries; use authentic references and clearly labeled original exhibition art.

## Accessibility & Inclusion

The user requires mobile support, keyboard navigation, and reduced-motion support. Preserve semantic navigation, labeled controls, visible focus, skip navigation, understandable status and empty states, readable layouts, and image alternatives. A specific formal conformance level has not been requested.
