# Window Tint Website Template

A window tinting website template by **Wilson Innovations** — a single-page marketing site for automotive and commercial window film businesses.

- **Build:** self-contained `index.html` — inline CSS + inline JS, works from `file://` and with JS disabled.
- **Status:** ships with a `noindex` robots meta (remove it when a client site goes live).
- **Fictional placeholder brand:** "Copper Coast Window Tint" serving the Tampa Bay Area. Swap the business name, phone, service area, reviews, and photos for the real client before launch.

## Sections

- Sticky header with text-us link and a click-to-call button
- Full-bleed hero photo with rating badge, headline, dual CTAs, and a ghost "Tint" wordmark
- Four-item stat band (rating, free quotes, experience, locally owned)
- Benefits grid — why window film
- Commercial feature band with photo and floating badge
- Heat, glare & privacy feature band (flipped layout)
- Automotive feature band with photo, checklist, and CTAs
- Six-card film lineup (automotive, commercial, solar, security, decorative, tint removal)
- Five-image work gallery with captions
- Full-bleed pull-quote divider over a darkened photo
- Five-card customer review wall
- Final call-to-action band over a darkened photo, plus hours
- Three-column footer with services, contact, and hours

## Design

- **Palette:** matte-black ink (`#0a0a0b`) + cool slate body text (`#9aa2ad`) with a warm copper-bronze signal (`#c67f43` → `#e2a866`) and warm paper (`#f2eee7`) headlines. "Smoked glass" glassmorphic panels over a living copper aurora and a fine film-grain overlay.
- **Fonts:** Bentham (classical serif display) + Wix Madefor Text (body/UI).
- **Motifs:** copper gradient text runs, glass-panel cards with hairline copper borders, floating photo badges, glow shadows on primary buttons.
- All motion is transform/opacity (plus one-shot blur reveals) and is gated behind `prefers-reduced-motion`. IntersectionObserver fade-ins with a scroll-sweep fallback. Simplified `AutoWindowTintingService` JSON-LD with `areaServed` only (no street address). Lazy-loaded below-fold images, visible focus rings, AA contrast.

## Customizing for a client

1. Replace brand name, phone (`tel:` / `sms:` links), and service area.
2. Rewrite the placeholder reviews and the pull-quote with the client's real testimonials.
3. Swap the photos in `images/` for the shop's own work — hero, feature bands, and the five gallery shots.
4. Update the JSON-LD business data and Open Graph / social tags.
5. Adjust hours in the CTA band and footer.
6. Remove the `noindex` robots meta + comment when going live.

Website by Wilson Innovations — https://wilsoninnovations.net
