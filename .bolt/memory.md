# Project memory

## Product intent & audience

- Multi-page portfolio/site collection with standalone brand landing pages: `Focinho_Mimado.html` (pet brand), `Cardeal_Afiacoes.html` (knife/tool sharpening), `Rosy_Cosmeticos.html` (cosmetics), and `biolink.html`.
- `biolink.html` confirmed as a link-in-bio page whose traffic largely arrives via social apps (Instagram, Threads, Facebook, TikTok). It includes WhatsApp contact and "Avalie no Google" (Google review) action buttons.
- Audience: end consumers of these small businesses; user maintains these pages for clients.

## Brand personality & voice

- Friendly, local/small-business tone per page; bio-link page uses a helpful, guiding voice ("open in your real browser") when social in-app browsers block links.

## Visual design & UX direction

- Self-contained single HTML pages at project root; shared images in `assets/` with brand-initial prefixes (`fm_` for Focinho Mimado).
- Bio-link page uses modals: an "escape-overlay" browser warning modal (with a browsers image) shown only when the page is opened inside Instagram/Threads/Facebook/TikTok in-app browsers; never shown for normal mobile/desktop browsers.
- Pattern for blocked-link UX: intercept taps on WhatsApp/review buttons inside social in-app browsers (tap shows the warning modal instead of navigating), plus a delayed automatic prompt after 5 seconds on page.

## Decisions, constraints & rationale

- Each brand page is independent/self-contained at root — keep new brand pages consistent with this pattern.
- Prefer WebP for new images.
- Browser-warning modal on bio-link intentionally delayed (5s) rather than immediate, and triggered immediately on WhatsApp/review taps, because those links fail inside social in-app browsers; rationale: avoid disrupting normal visitors and catch users exactly when they hit the broken-link problem.

## Open questions & assumptions

- Whether brand pages share styling or are fully independent; check if a common design system emerges.
- Which client/brand the bio-link page belongs to still unclear.