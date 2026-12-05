# Project memory

## Product intent & audience

- Project is a multi-page portfolio/site collection containing standalone HTML pages, including landing pages for distinct brands: `Focinho_Mimado.html` (pet-related brand, likely pet grooming/snacks), `Cardeal_Afiacoes.html` (knife/tool sharpening business), `Rosy_Cosmeticos.html` (cosmetics), and `biolink.html` (link-in-bio page).
- Audience appears to be end consumers of these small businesses; user seems to manage/maintain these pages for clients.

## Brand personality & voice

- Not yet inferred. Brands suggest a friendly, local/small-business tone per page (pet care, cosmetics, sharpening services).

## Visual design & UX direction

- Pages are self-contained single HTML files at project root, with shared images stored in `assets/` (e.g., `Focinho_Mimado.html` uses `assets/fm.webp`, `assets/fm_a.webp`, `assets/fm_b.webp`).
- Naming convention: brand-name HTML files with underscores; brand-specific assets prefixed by brand initials (`fm_` for Focinho Mimado).
- No shared framework/build system inferred so far; plain HTML with per-page assets.

## Decisions, constraints & rationale

- Structure decision: each brand page is independent/self-contained at root rather than in folders — keep new brand pages consistent with this pattern.
- WebP format used for images — prefer WebP for new assets.

## Open questions & assumptions

- Assumed `Focinho_Mimado.html` is a pet-brand landing page — verify actual content.
- Unknown whether pages share styling or are fully independent; check if any common design system emerges across pages.
- Purpose of `biolink.html` (whose bio link? which platform?) unclear.