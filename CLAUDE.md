# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the website for **Silver Blue Landscaping**, a premium residential landscaping service in Las Vegas, NV, operating under JD Chavez Holdings LLC. The site is a single-page, static HTML file — all CSS and JS are embedded inline. No frameworks. No build tools. No external dependencies except Google Fonts.

---

## Commands

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build to dist/
npm run preview  # Preview production build locally
npm run lint     # TypeScript type-check (no emit)
npm run clean    # Remove dist/
```

The Vite/React/TypeScript scaffold exists but the React entry point (`src/main.tsx`) is intentionally disabled. All content, styling, and interactivity live directly in `index.html`. Changes to the site mean editing `index.html`, not React components. Do not add Tailwind config to `vite.config.ts` — styling is configured inline in `index.html`.

---

## Business Context

**Business model:** Service arbitrage — operator manages clients and marketing, licensed subcontractors perform the work.

**Target market:** HOA homeowners in Summerlin, Henderson, Anthem, Green Valley, Rhodes Ranch, Spring Valley, North Las Vegas, Southwest Las Vegas.

**Key market insight — Las Vegas turf law:**
Nevada Assembly Bill 356 bans nonfunctional turf irrigation at HOA, commercial, and multi-family properties by January 1, 2027. The SNWA currently offers up to $5/sq ft in rebates for grass-to-desert conversions. Desert conversion and xeriscaping is the highest-demand service in the Las Vegas market right now — position it prominently.

**Services offered:**
- Lawn Maintenance (weekly mowing, edging, blowing, trimming)
- Desert Conversion & Xeriscaping (sod-to-desert, native plants, decomposed granite, drought-tolerant installs — SNWA rebate eligible)
- Drip Irrigation Installation (design, install, controller setup)
- Sod Installation (residential only — still legal for single-family homes)
- Seasonal Cleanup (debris removal, edge reset, haul-away)
- Fertilization & Weed Control

---

## Brand Identity

**Name:** Silver Blue Landscaping
**Tagline:** "Las Vegas's Most Trusted Landscaping"
**Tone:** Premium, local, trustworthy. Elevated but approachable. Not corporate. Not budget contractor.

**Color palette (CSS variables):**
```css
--color-primary:      #2D6A2D;  /* Forest Green */
--color-secondary:    #1A4F7A;  /* Deep Navy */
--color-accent:       #C0C8D0;  /* Silver / Cool Grey */
--color-bg:           #FFFFFF;
--color-text:         #1C1C1C;
--color-text-muted:   #5A5A5A;
--color-surface:      #F4F8F4;  /* Light green tint for section backgrounds */
```

**Typography:**
- Use Google Fonts only
- Display/headline font: a refined serif (e.g., Playfair Display, Cormorant Garamond) — for H1, H2, section titles
- Body font: a clean, readable sans-serif (e.g., DM Sans, Outfit, Nunito) — for all body copy, nav, buttons
- No Arial, Inter, Roboto, or system fonts

**Visual style:**
- No clipart, no cartoon imagery, no stock contractor photos
- CSS-only backgrounds: gradient meshes, subtle SVG leaf/organic accents, diagonal section breaks
- Generous white space, clean layout, soft shadows
- Abstract water/nature textures for depth

---

## Page Structure

Build one single scrolling page with these sections in order. Every section must be fully written — no lorem ipsum, no placeholder copy.

### 1. Header / Nav
- Sticky, shrinks and gains background on scroll
- Logo: text "Silver Blue Landscaping" with small inline leaf SVG icon
- Nav links: Services | How It Works | Service Areas | Reviews | Contact
- CTA button in nav: "Get a Free Quote" → anchors to `#quote`
- Mobile: hamburger menu, full-width slide-down

### 2. Hero
- H1: "Your Yard. Elevated."
- Subheadline: "Professional landscaping, lawn care, and desert conversion services for Las Vegas homeowners — no contracts required."
- Primary CTA: "Get My Free Quote" → `#quote`
- Secondary CTA: "View Our Services" → `#services`
- Trust bar (3 items): ✓ Licensed & Insured | ✓ No Long-Term Contracts | ✓ Same-Week Start Available
- Background: full-width green-to-navy diagonal gradient mesh, subtle CSS noise texture, white text

### 3. Market Callout Banner (insert between Hero and Services)
- Narrow full-width banner in Forest Green
- Copy: "⚠️ Las Vegas turf removal deadline: January 1, 2027. HOA properties must convert nonfunctional grass — and SNWA is paying up to $5/sq ft in rebates. We handle the full conversion. [Learn More →]" → anchors to the Desert Conversion service card
- Creates urgency and demonstrates knowledge of local law

### 4. Services (`id="services"`)
- Section headline: "Everything Your Yard Needs"
- Subheading: "From weekly maintenance to full desert conversions — we handle it all."
- 6 service cards in a responsive grid (3 across desktop, 2 tablet, 1 mobile):
  1. **Lawn Maintenance** — Weekly mowing, edging, blowing, and trimming. Keeps your lawn sharp year-round.
  2. **Desert Conversion & Xeriscaping** — Convert grass to a low-maintenance, water-smart desert landscape. SNWA rebate eligible. Drought-tolerant plants, decomposed granite, natural rock. *(highlight this card — it is the flagship high-value service)*
  3. **Drip Irrigation** — Custom design, installation, and controller setup. Cut water waste and keep every plant properly fed.
  4. **Sod Installation** — Fresh sod for residential front and backyards. Immediate results, properly prepped soil.
  5. **Seasonal Cleanup** — Deep cleanup, debris removal, edge reset, and haul-away.
  6. **Fertilization & Weed Control** — Seasonal fertilization and pre-emergent weed treatment. Keep turf thick and weed-free.
- Card hover: lift shadow + green left border accent
- The Desert Conversion card should be visually distinguished (slightly larger, accent color border, "Most Requested" badge)

### 5. How It Works
- Section headline: "Simple from Start to Finish"
- 3 steps (horizontal desktop, vertical mobile):
  1. Get a Free Quote — Fill out our quick form. We respond within 2 hours with a tailored price.
  2. We Schedule Your Service — Pick a start date. No lengthy onboarding, no contracts to sign.
  3. Sit Back and Enjoy — Licensed professionals handle everything. You get a beautiful yard, every time.
- Large decorative "01" / "02" / "03" background text behind each step

### 6. Why Choose Us
- 4 trust pillars in a 2x2 grid:
  1. Licensed & Fully Insured
  2. No Long-Term Contracts
  3. Fast, Reliable Scheduling
  4. Local Las Vegas Experts (mention desert climate, HOA standards, AB 356 compliance)

### 7. Service Areas (`id="areas"`)
- Tag list: Summerlin · Henderson · Anthem · Green Valley · Rhodes Ranch · Spring Valley · North Las Vegas · Southwest Las Vegas
- Note: "Not sure if we cover your neighborhood? Fill out the quote form and we'll confirm within 2 hours."

### 8. Testimonials (`id="reviews"`)
- 3 review cards, 5-star each
- Reviewer 1: Maria T., Summerlin — lawn maintenance
- Reviewer 2: James R., Henderson — reliability + pricing
- Reviewer 3: Sofia M., Anthem — desert conversion / HOA compliance angle
- Each card: stars, review text, name + neighborhood, green circle initials avatar

### 9. Quote Form (`id="quote"`)
- Section headline: "Get Your Free Quote"
- Subheading: "We respond within 2 hours — usually faster. No commitment required."
- Fields:
  1. Full Name (required)
  2. Email Address (required)
  3. Phone Number (required)
  4. Service Address (required)
  5. Service Needed (dropdown, required): Lawn Maintenance | Desert Conversion / Xeriscaping | Drip Irrigation | Sod Installation | Seasonal Cleanup | Other
  6. Yard Size (dropdown, required): Small (under 1,500 sq ft) | Medium (1,500–3,000 sq ft) | Large (3,000+ sq ft) | Not Sure
  7. Message / Additional Details (textarea, optional)
- Submit button: "Send My Request →" in Forest Green
- Below button: "🔒 Your information is never sold or shared."
- On submit: JS validation → 500ms loading spinner → success message: "Thanks, [First Name]! We got your request and will reach out within 2 hours."

### 10. Footer
- Logo + tagline
- 3 columns: Brand blurb | Quick links | Contact info
- Bottom bar: © 2025 Silver Blue Landscaping | JD Chavez Holdings LLC | Las Vegas, NV
- Thin green top border

---

## What NOT to Build

- **No pricing section** — do not include any pricing table, plan cards, or monthly cost figures anywhere on the site. All pricing inquiries go through the quote form.
- No "Most Popular" plan badges
- No subscription or plan tier comparison
- No pricing in service card descriptions (not even "starting at")

---

## Technical Requirements

- **Single `index.html` file** — all CSS in `<style>`, all JS in `<script>` at bottom of `<body>`
- **No external dependencies** except Google Fonts CDN in `<head>`
- **No jQuery, no Bootstrap, no animation libraries**
- **Mobile-first responsive** — tested at 375px, 768px, 1024px, 1440px
- **Scroll animations** — IntersectionObserver + CSS class toggling (no library)
- **Sticky header** — transparent on load, white + shadow on scroll
- **Active nav highlighting** — updates as user scrolls through sections
- **Back-to-top button** — fades in after 400px scroll
- **Form validation** — HTML5 + JS, required fields, valid email and phone format
- **Smooth scroll** — `scroll-behavior: smooth` on `:root`
- **Comment each section** — `<!-- SECTION: HERO -->`, `<!-- SECTION: SERVICES -->`, etc.
- **No broken links** — all CTAs anchor to correct section IDs
- **Accessible** — semantic HTML5, ARIA labels on interactive elements, sufficient color contrast

---

## SEO Requirements

Include in `<head>`:
```html
<title>Silver Blue Landscaping | Las Vegas Lawn Care & Landscaping</title>
<meta name="description" content="Professional landscaping, lawn maintenance, desert conversion, and drip irrigation for Las Vegas homeowners. Serving Summerlin, Henderson, Anthem, and surrounding areas. No contracts. Free quotes within 2 hours.">
<meta name="keywords" content="Las Vegas landscaping, lawn care Las Vegas, desert conversion Las Vegas, xeriscaping Henderson, drip irrigation Summerlin, lawn service near me, SNWA rebate landscaping">
<meta name="robots" content="index, follow">
<meta property="og:title" content="Silver Blue Landscaping | Las Vegas">
<meta property="og:description" content="Premium landscaping and lawn care for Las Vegas homeowners. No contracts. Free quotes within 2 hours.">
<meta property="og:type" content="website">
<link rel="canonical" href="https://silverbluelandscaping.com">
```

Include **LocalBusiness JSON-LD** schema with name, phone, address, areaServed (all 8 neighborhoods), openingHours, priceRange.

Include **FAQPage JSON-LD** with these 5 questions:
1. Do you require a long-term contract? → No, all services are month-to-month.
2. How quickly can you start? → Most clients get same-week service.
3. Do you handle SNWA turf rebate conversions? → Yes — we manage the full desert conversion process.
4. Are you licensed and insured? → Yes, all technicians are Nevada-licensed with full liability coverage.
5. Do you serve my neighborhood? → List all 8 service areas, direct to quote form to confirm.

---

## Animations

- Hero headline/subheadline: staggered fade-in + slight upward translate on page load (CSS keyframes)
- All section content: fade-in on scroll via IntersectionObserver
- Service cards: hover lift + green left border
- Desert Conversion card: subtle pulse or glow on load to draw attention
- Nav CTA button: pulse animation for first 3 seconds on load, then stops
- Back-to-top: smooth fade-in/out based on scroll position
- Form submit button: loading spinner state during 500ms delay

---

## Output Rules

1. Output the complete `index.html` file — nothing cut short
2. Every section fully written — no "add content here," no TODO comments
3. Replace `[INSERT PHONE]` and `[INSERT EMAIL]` placeholders before building if values are provided
4. File must be immediately deployable — drag to Netlify or upload to any static host
5. Pass basic HTML5 validation — no unclosed tags, no deprecated attributes
