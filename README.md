# Kiln

> **Preview: the full template is being built by the Pinies.** This repository is a small working EmDash site: its home page is the accepted design, and the rest is EmDash's own `starter-cloudflare` template. The Pinies' real build lands here later.

A warm EmDash shop for a potter's small firings, its pieces an EmDash collection and its checkout Stripe's hosted page.

The pieces, the studio's notes and the plain pages are EmDash content, seeded from `seed/seed.json` and edited in the admin or, with EmDash's Edit mode turned on, in place on the page itself: a piece's title, its line, its price, its photo and its description, a note's title, excerpt, photo and text, and a page's title and text. The preview home's words are still written into `src/pages/index.astro`, so Edit mode does not reach them yet.

![Kiln's home page](.piny/preview.webp)

## Demo

The live demo: [kiln.piny.cloud](https://kiln.piny.cloud/).

## Start it

- **In Piny:** pick it in the Templates tab.
- **Outside Piny:** `npm create astro -- --template github:pinylabs/kiln`, then `pnpm install` and `pnpm dev`, and open `/_emdash/admin` to set up the site.

It needs Node 22 or later and pnpm. On Cloudflare it uses a D1 database (`DB`) and an R2 bucket (`MEDIA`), as EmDash's Cloudflare templates do.

## Build and deploy it

It runs on Cloudflare Workers and keeps its content in Cloudflare's services, named in `wrangler.jsonc`: a D1 database (`DB`) and an R2 bucket for media (`MEDIA`). To put it on your own Cloudflare account:

1. Sign in with Wrangler: `pnpm exec wrangler login`.
2. Make the database and the bucket, and put the database's id that Wrangler prints into `wrangler.jsonc`, as its `database_id`:

   ```sh
   pnpm exec wrangler d1 create kiln
   pnpm exec wrangler r2 bucket create kiln-media
   ```

3. Build and deploy: `pnpm run deploy`, which runs `astro build` and then `wrangler deploy`.

Then open `/_emdash/admin` on the deployed site to set it up. Cloudflare's [Astro guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) and Wrangler's [commands](https://developers.cloudflare.com/workers/wrangler/commands/) say more.

## Its look

The pages are styled with Tailwind CSS 4. Every colour, face, size, radius and measure is a token in `src/styles/theme.css`, so the look changes there; `src/styles/global.css` holds the motion, the hero's arch and the styles for what EmDash renders itself. Light and dark follow the visitor's system, and all motion stops under `prefers-reduced-motion`.

## Photos and video

The site's own copies are in `seed/media`, each at the width its largest place needs, with the one photo only the home shows in `src/assets/home`. The seed brings the files in `seed/media` into the site's media library (R2, and the local copy of it in development), so an editor can replace any piece's or note's photo in the admin or in place, and the pages draw them through EmDash's `<Image>` at the sizes each place needs. Each `$media` entry in `seed/seed.json` names its file by the repository's raw address at the commit that added it, since EmDash only downloads seeded media from a public address. The preview home draws the same files, and its own one, through Astro's `<Image>` as WebP.

- Home: the hero, first of three: [Annie Spratt](https://unsplash.com/@anniespratt) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/white-ceramic-mug-on-wooden-table-top-n42ogaQn32o), kept as `src/assets/home/grey-mug-on-wood.jpg`.
- Home: the hero, second; a product: [Tom Crew](https://unsplash.com/@tomcrewceramics) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/two-white-ceramic-bowls-bgIO-u4GEfI), kept as `seed/media/piece-rice-bowls.jpg`.
- Home: the hero, third; a product: [Tom Crew](https://unsplash.com/@tomcrewceramics) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/four-round-white-ceramic-bowls-on-white-surface-YA2E3d7a9Wo), kept as `seed/media/piece-pasta-bowls.jpg`.
- Home: a product: [Liu T. Corriveau](https://unsplash.com/@liutcorriveau) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/a-simple-white-bowl-on-a-white-background-ka8gj7iAMMk), kept as `seed/media/piece-plain-bowl.jpg`.
- Home: a product; the product page: [Katja Vogt](https://unsplash.com/@folkmade) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/two-white-ceramic-mug-CipURjPCXOo), kept as `seed/media/piece-morning-mug-pair.jpg`.
- Home: the studio band; the note on firing nº 14: [Earl Wilcox](https://unsplash.com/@earl_plannerzone) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/person-in-blue-denim-jeans-making-clay-pot-7ZK_CuHroq4), kept as `seed/media/potter-at-the-wheel.jpg`.
- The product page: made by hand: [Anne Nygård](https://unsplash.com/@polarmermaid) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/hands-shaping-ceramic-bowl-rim-G4IB-r6nsJI); the preview's pages do not show it yet, so the repository keeps no copy of it.
- Home: a product: [Odiseo Castrejon](https://unsplash.com/@edgarraw) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/person-holding-ceramic-mug-RuKqwXCwEos), kept as `seed/media/piece-moss-mug.jpg`.

## Licence

MIT. Built on EmDash's `starter-cloudflare` template, MIT, Copyright 2026 Cloudflare Inc.; its notice is kept in [LICENSE](LICENSE). Made by the Pinies in [Piny](https://piny.studio/). The Piny Studio mark in `public/brand` is Piny's and is not covered by this template's MIT licence.

The footer shows the five Pinies who made the site, drawn as Piny draws them, in `src/components/PiniesFaces.astro`. From left to right: Sara, the Designer (a violet circle, with her pencil); Kai, the Developer (a coral triangle, with a laptop); Your Innie, in the middle and a little larger (a green square, with the golden key); Lee, QA (an amber hexagon, with a magnifying glass); and Mia, the Reviewer (a blue diamond, with a lightbulb). Beside "EmDash" in the footer is EmDash's mark, `src/components/EmDashMark.astro`: the `LogoIcon` of `@emdash-cms/admin` 1.4.0, MIT, Copyright 2026 Cloudflare Inc.

The fonts, Instrument Serif and Inter, come from their Fontsource packages, installed from the lockfile, and Astro serves them from the site itself: no font service is asked. Each is under the SIL Open Font License 1.1, which its package holds.
