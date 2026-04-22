# Hotel Playa Mazatlán — v0 Restyle

## Original Problem Statement
Client proposal mockup. Wireframes had solid content/layout but picked up the dated
"2000s hotel-site" styling (gold + cream + Playfair Display everywhere). The
attached reference image (seaside resort) represents the target aesthetic:
stone/charcoal palette with a subtle sea accent, generous whitespace, large
display type as accents, glassmorphic cards replacing outlined icons, and
modern buttons. Keep all content intact. Keep the hero sections and the rooms
image accordion exactly as they are. Preserve galleries. Restyle only.

## User-Confirmed Choices
- Brand name: **Hotel Playa Mazatlán** (unchanged)
- Copy: keep, tweak where needed (nothing required so far)
- Palette: stone/charcoal with subtle sea accent (from the reference image)
- Hero sections: **left untouched** — including the Playfair Display serif font
- Rooms image accordion: **left untouched**
- Galleries (audience, offers, destino, fotos, etc.): **left untouched**
- Focus areas: palette, typography, whitespace, big-letter accents, glass cards
  in place of dated icons, modern (2026) buttons.

## Architecture
Static HTML site (no framework). 12 top-level HTML pages with embedded CSS.
Served via `python3 -m http.server 3000 --directory /app` (under supervisor
`frontend` program).

## What Was Implemented (2026-01-21)
- Added `/app/styles/brand.css` — a single override stylesheet that re-tokens
  the palette, swaps typography, rebuilds the amenities as glass cards, and
  redesigns every button as a modern pill with a shine-sweep hover. Hero and
  rooms accordion explicitly opt-out so the Playfair Display serif is
  preserved exactly where the client wanted it.
- Injected `<link rel="stylesheet" href="styles/brand.css">` into every HTML
  page so the overrides win the cascade without touching any existing styles
  or markup.

### Design system (brand.css)
- **Palette**: `--ink` #121518, `--stone-50` #F6F4EE, `--sea` #7A9AA6,
  `--sea-deep` #4E6E7B (replaces gold). `--sand` redefined to warm stone.
- **Typography**
  - Hero (unchanged): Playfair Display (via existing `--font-display`)
  - Non-hero headings & big accents: **Grift** — client-preferred geometric
    display face, loaded locally from `/app/grift-geometric-typeface/*.otf`
    via `@font-face` in brand.css (weights 100–700, plus italic 300/400)
  - Body: **Manrope**
- **Whitespace**: every non-hero section pushed to 140–160px vertical padding
  with generous gaps between eyebrow/heading/body.
- **Glass cards**: `.amenity-card` becomes a glassmorphic tile (backdrop-blur
  22px, hairline border, translucent white fill) on a charcoal atmosphere.
  Numbered 01–08 via CSS counters. Legacy outlined SVG icons hidden.
- **Buttons**: unified pill system (`btn-gold`, `btn-primary`, `btn-ghost`,
  `btn-outline`, `btn-submit`, `newsletter-btn`, `offer-cta`). Solid ink fill
  with sea-deep hover, or hairline ghost that fills to ink. A 1s shine sweep
  pseudo-element runs on hover, plus a subtle magnetic lift and soft shadow.
- **Preserved**: `.hero *`, `.room-accordion *`, `.col-btn-*`, and the image
  galleries in audience / offers / destino / fotos.

## Core Requirements (static)
- Visual match to the seaside resort reference on first impression
- Zero changes to content, layout structure, hero section, rooms accordion,
  or other existing galleries
- Works across all 12 HTML pages

## What's Working
- Homepage, habitaciones, bodas, todo-incluido, ofertas, restaurantes,
  destino, atracciones, fotos, negocios, and both wireframe pages all pick
  up the restyle automatically.
- Hero sections remain pixel-identical to the original (Playfair italic,
  rating glass badge, video bg, bounce caret).
- Rooms image accordion identical to before.
- Amenities section now mirrors the reference's "Hotel Services" block.

## Prioritized Backlog (P0/P1/P2)
- **P1 — copy-length QA pass**: With the new typographic scale, some Spanish
  headlines run long on narrow viewports; may want to hand-tune a few line
  breaks on habitaciones / ofertas / bodas hero H1s.
- **P1 — English parity check**: EN language toggle exists but EN copy not
  present; when added, re-check the new Bricolage sizes against English
  strings (they tend to run shorter — may want tighter clamp).
- **P2 — image curation**: A handful of stock photos (audience, offers,
  destino) could be swapped for images that lean into the stone/sea palette
  to deepen cohesion.
- **P2 — mobile polish**: Verify amenities glass cards at <480px; consider
  a 2-up on the smallest screens.
- **P2 — optional**: add a tiny SVG sea-wave divider between stone and
  charcoal sections for an extra editorial touch.

## Next Action Items
- Hand the build to the client (first-impression v0). Gather feedback on
  palette / type hierarchy / button personality.
- When approved, port the tokens + button system into a real component
  library if this proposal converts.

## Notes
- The supervisor `frontend` program was repointed to serve `/app` as a static
  site. `/app/frontend/package.json` was created purely as a shim so
  `yarn start` (supervisor contract) runs `python3 -m http.server 3000`.
- No backend, no database, no auth. Nothing MOCKED.
