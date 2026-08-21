# BÈLICO INK — demo site

**Slug:** `belico-ink`
**Live:** https://wilsoninnovations.net/belico-ink/
**Built:** 2026-08-20 · Wave 64, lead index 6
**Tier:** 2 (Showpiece / Night Shift — dark premium)

## Business (provenance)

All facts on this page come from the wave 64 manifest entry (`wave64_manifest.json`, `index: 6`),
which was sourced from the business's Google Business Profile. Nothing else was invented or added.

| Field | Value |
| --- | --- |
| Business | BÈLICO INK (accented brand name preserved verbatim, UTF-8, everywhere) |
| Category | Tattoo studio |
| Phone | (813) 441-4241 — GBP-matched, used in all display text, `tel:`/`sms:` links and JSON-LD |
| Address | 902 E Reynolds St, Plant City, FL 33563 (Hillsborough County) |
| Rating | 5.0 across 33 Google reviews — free use per rating doctrine (≥4.7); shown in hero chip, stat band, reviews section and JSON-LD `aggregateRating` |
| Hours | Mon–Fri 9:00 AM – 5:00 PM; Sat & Sun closed — presented exactly as the manifest lists them |
| Website before this demo | None (`website_status: none`) |
| Owner | **Not stated anywhere.** `owner_name` is null in the manifest; nobody is named or implied as owner. |

### Artists
Reviewers name two artists: **Angel Leiva** (full name published by multiple reviewers) and **Jose**
("Mr. Jose"). Both are presented as artists only — no ownership, no titles, no invented specialties.
A third roster card quotes a reviewer describing the wider team, so the multi-artist shop is
represented without naming anyone who was not named in a review.

### Reviews
Five Google reviews, quoted **verbatim** and attributed first name + last initial, no dates:
Kayla A., Katherine M. (×2), Chris G., Amaterasu K., Maria M. The 5.0 / 33 aggregate appears as a
score panel and stat items — **never styled as a quote**. No review cards were fabricated.

### Hours anomaly (softened, not editorialized)
Mon–Fri only is unusual for a tattoo studio. The page frames the schedule as
"by appointment, Mon–Fri studio hours" and adds: *"For weekend availability, contact the studio by
phone or DM to confirm."* No claim is made about whether weekend appointments exist. Verify on the call.

### Address / map
Address is shown as text with a Google Maps **search** link. No embedded map — the storefront should
be confirmed on the call first (per manifest guidance).

## ZERO-TATTOO-IMAGERY MANDATE — HONORED

**This site contains no photography of any kind.** There are zero `<img>` elements in `index.html`.
No stock tattoo photos, no tattooed skin, no machines on skin, no other artists' work, no AI-generated
tattoo art. Every visual on the page — the copper ember aurora, film grain, hairline engrave grid,
ghost display type, ornament rules, icons — is pure CSS or inline SVG.

**Image IDs used: none.** Nothing was downloaded from Unsplash or any stock source, so the global
dedup grep (`(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` across `websites/*/index.html`,
`websites/*/README.md`, `templates/*/index.html`) has **zero overlap** by construction. Verified
before and after build: `grep` over this folder returns 0 matches. `photo-1735494033576` landmine: not
applicable — no stock imagery at all.

The single asset in `images/` is `og-preview.jpg` (1200×630), **generated locally** with Pillow — a
typographic/abstract link-preview card: the BÈLICO INK wordmark in Bebas Neue on obsidian with copper
ember glows, an ornament rule, the 5.0 / 33 rating line and the phone number. No photography, no
tattoo imagery, no third-party image source.

If Wilson gets photo permission on the call, the studio's **own healed work** can be added later.

## Design

- **Palette (distinct from all siblings):** obsidian black `#080706` / `#0E0C0A` / `#141110`,
  **burnt copper** `#B4541F` → `#CE6C31` → `#E29C6B` (matte and red-leaning, deliberately not the
  polished copper of barberiish, not sol-canvas's sienna, not artisans' aged brass), smoke grey
  `#9A938C` with chalk `#EFEAE4` type.
- **Type:** Bebas Neue (condensed caps display) + Sarabun (body/UI) — a pair used by no known sibling.
- **Hard-edged identity:** 3px radii, hairline borders, engraved grid overlay — a deliberate contrast
  to the soft 16px-radius tattoo siblings.
- Self-contained single file: inline CSS, ~40 lines of vanilla JS. Google Fonts is the only external
  request. Safe on `file://` and with JavaScript disabled (reveals are `.js`-gated, so with no JS
  everything renders visible). All motion respects `prefers-reduced-motion`.
- Sticky header with always-visible click-to-call (icon-only ≤600px). **No bottom mobile call bar.**
- Verified at true 390px and 1440px in Edge: zero horizontal overflow, H1 wraps to 2 lines at 390px,
  full hero stack above the fold at 1440×900, tap targets ≥44px.

## Meta

- `<meta name="robots" content="noindex">` + `<!-- DEMO: remove noindex when site goes live -->`
- Title / OG / Twitter carry the real business name and locality, with the accent intact.
- JSON-LD `TattooParlor` with address, phone, Mon–Fri opening hours and the 5.0 / 33 aggregate rating.
  No `priceRange` — pricing was never evidenced.
- Exactly one footer credit: "Website by Wilson Innovations" → https://wilsoninnovations.net
