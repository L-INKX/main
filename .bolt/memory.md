# Project memory

## Product intent & audience

- Multi-page portfolio/site collection with standalone brand landing pages: `Focinho_Mimado.html` (pet brand), `Cardeal_Afiacoes.html` (knife/tool sharpening), `Rosy_Cosmeticos.html` (cosmetics), and `biolink.html`.
- `biolink.html` confirmed as a link-in-bio page whose traffic largely arrives via social apps (Instagram, Threads, Facebook, TikTok). Includes WhatsApp contact and "Avalie no Google" (Google review) buttons.
- Audience: end consumers of these small businesses; user maintains these pages for clients.

## Brand personality & voice

- Friendly, local/small-business tone per page; bio-link page uses a helpful, guiding voice instructing users to leave in-app browsers ("Abrir no Navegador Real").

## Visual design & UX direction

- Self-contained single HTML pages at project root; shared images in `assets/` with brand-initial prefixes (`fm_` for Focinho Mimado).
- Bio-link page uses modals: an "escape-overlay" browser warning modal (with a browsers image) shown only inside Instagram/Threads/Facebook/TikTok in-app browsers; never for normal mobile/desktop browsers.
- Established pattern for blocked-link UX inside social in-app browsers:
  - **Every button/link on the page** (WhatsApp, Instagram, Localização, Promoção, Compartilhar, Avaliar, etc.) is intercepted — taps open the warning modal instead of navigating.
  - Modal also auto-opens after 5 seconds of inactivity on page.
  - Modal's own actions ("Abrir no Navegador Real" and ✕ close) are exempt from interception and work normally.
  - Normal browsers are unaffected; all buttons navigate as usual.

## Decisions, constraints & rationale

- Each brand page is independent/self-contained at root — keep new brand pages consistent with this pattern.
- Prefer WebP for new images.
- Escape modal interception was expanded from just WhatsApp/review buttons to **all** interactive elements, per user's explicit request: in-app browser links break broadly, so any tap should immediately teach the user to exit to a real browser. Modal actions must remain exempt.
- Auto-prompt stays delayed (5s) to avoid disrupting users who interact via taps; tap interception is immediate.

## Open questions & assumptions

- Whether brand pages share styling or are fully independent; check if a common design system emerges.
- Which client/brand the bio-link page belongs to still unclear.