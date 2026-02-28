# CLAUDE.md — Project Brain
## Sweet&Salt Cafe Bakery Website

> **This file is the single source of truth for the project.**
> Read this before touching any code. Update it as things evolve.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Goals & Success Criteria](#2-goals--success-criteria)
3. [Business Research Summary](#3-business-research-summary)
4. [Tech Stack](#4-tech-stack)
5. [Architecture & File Structure](#5-architecture--file-structure)
6. [Design System](#6-design-system)
7. [Section-by-Section Breakdown](#7-section-by-section-breakdown)
8. [Menu Data](#8-menu-data)
9. [Content & Image Requirements](#9-content--image-requirements)
10. [Development Phases](#10-development-phases)
11. [Current Status](#11-current-status)
12. [Decisions & Rules](#12-decisions--rules)
13. [SEO & Meta Tags](#13-seo--meta-tags)
14. [Third-Party Integrations](#14-third-party-integrations)
15. [Commands Reference](#15-commands-reference)

---

## 1. Project Overview

| Field | Detail |
|---|---|
| **Project** | Official website for Sweet&Salt Cafe Bakery LLC |
| **Client** | Sweet&Salt Cafe Bakery LLC (bakery owner) |
| **Built By** | Haseeb |
| **Business Type** | Artisan bakery, cafe, and restaurant |
| **Location** | 2413 N Clark St, Chicago, IL 60614 (Lincoln Park) |
| **Goal** | Create a clean, modern single-page website that matches the bakery's existing brand identity |
| **Type** | Static single-page HTML/CSS/JS — no framework, no build tool |
| **Hosting Target** | TBD (GitHub Pages / Netlify / Vercel recommended) |
| **Started** | February 2026 |

### What We Are Building

A **warm-toned, modern, single-page scrolling website** for Sweet&Salt Cafe Bakery LLC — an artisan European-inspired bakery and cafe in Chicago's Lincoln Park neighborhood. The site will:

- Match the bakery's existing brand identity (logo, color palette, and aesthetic from their Instagram)
- Showcase their full menu, gallery of food, and catering services
- Redirect online ordering to their existing Toast ordering system (no custom ordering built)
- Display real Google reviews as social proof
- Provide location, hours, and contact details with an embedded map
- Be fully responsive across mobile, tablet, and desktop

### What We Are NOT Building

- No online ordering system (redirect to existing Toast page)
- No blog or CMS
- No user accounts or login
- No payment processing
- No backend server — purely static files

---

## 2. Goals & Success Criteria

### Must Have (MVP)

- [ ] All 8 sections built and populated with real content
- [ ] Bakery's actual logo displayed in navbar and footer
- [ ] Full menu with categories and prices displayed
- [ ] "Order Online" button redirecting to Toast ordering page
- [ ] Embedded Google Map showing bakery location
- [ ] Accurate hours, phone, and address
- [ ] Mobile-responsive on all screen sizes (320px to 1920px+)
- [ ] Smooth scroll navigation between sections
- [ ] Brand colors matching existing Instagram/Google identity

### Should Have

- [ ] Scroll-triggered fade-in animations for sections
- [ ] Sticky/smart navbar that appears on scroll-up
- [ ] Gallery with lightbox or modal image preview
- [ ] Hover effects on menu items and gallery images
- [ ] Social media links (Instagram) in navbar and footer
- [ ] Click-to-call phone number on mobile
- [ ] Smooth parallax or subtle background effects on hero

### Nice to Have

- [ ] Instagram feed embed or link integration
- [ ] Google Analytics tracking
- [ ] Open Graph meta tags for social sharing preview
- [ ] Lazy loading for gallery images
- [ ] Loading animation on page load
- [ ] Custom favicon using brand logo
- [ ] Schema.org structured data for local business (SEO)

---

## 3. Business Research Summary

All information below was gathered from Google Maps, Google Reviews, Instagram (@sweetsaltcafebakery), Grubhub, DoorDash, Uber Eats, and Toast.

### Business Identity

| Field | Detail |
|---|---|
| **Legal Name** | Sweet&Salt Cafe Bakery LLC |
| **Display Name** | Sweet & Salt Cafe and Bakery |
| **Instagram Handle** | @sweetsaltcafebakery |
| **Instagram Followers** | 1,581 |
| **Instagram Posts** | 40 |
| **Google Rating** | 4.5 stars (122 reviews) |
| **Category** | Bakery · Cafe · American · Restaurant |
| **Self-Description** | Artisan Bakery · Fresh pastries & custom desserts |
| **European Influence** | Inspired by Parisian patisseries and Viennese konditorei |
| **Phone** | (248) 752-7367 |
| **Address** | 2413 N Clark St, Chicago, IL 60614 |
| **Neighborhood** | Lincoln Park, Chicago |
| **Price Range** | $20–30 per person |
| **Status** | Relatively new business |

### Hours of Operation

| Day | Hours |
|---|---|
| Monday | 8:00 AM – 7:00 PM |
| Tuesday | Closed |
| Wednesday | 8:00 AM – 7:00 PM |
| Thursday | 8:00 AM – 7:00 PM |
| Friday | 8:00 AM – 7:00 PM |
| Saturday | 8:00 AM – 7:00 PM |
| Sunday | 8:00 AM – 7:00 PM |

### Business Attributes (from Google)

| Attribute | Value |
|---|---|
| **Accessibility** | Wheelchair accessible entrance |
| **Service Options** | Onsite services, Takeout |
| **Offerings** | Coffee, Breakfast |
| **Amenities** | Restroom |
| **Planning** | Quick visit |
| **Payments** | Credit cards, Debit cards, NFC mobile payments |
| **Parking** | Paid street parking |

### Online Ordering Platforms

| Platform | Status |
|---|---|
| **Toast** (direct ordering) | Active — PRIMARY redirect target |
| **DoorDash** | Active |
| **Uber Eats** | Active |
| **Grubhub** | Active |
| **Postmates** | Active |
| **Joe Coffee App** | Active |

**Toast Ordering URL:** `https://www.toasttab.com/local/order/sweet-salt-cafe-bakery-2413-2415-north-clark-street`

### Instagram Highlight Categories

1. Custom Cakes
2. Breakfast Menu
3. Pastries
4. Baking Goods
5. Drinks

### Services Offered

1. **Dine-in / Takeout** — Primary daily service
2. **Catering Service** — Actively promoted on Instagram ("Elevate your next party with handcrafted meals, buffet service, and stress-free catering from local experts")
3. **Custom Cakes** — Made to order
4. **Online Ordering** — Via Toast and delivery platforms

### Google Review Highlights

| Review Theme | Mention Count |
|---|---|
| Croissants | 16 mentions |
| Latte | 9 mentions |
| Drinks | 7 mentions |
| Mango Matcha | 6 mentions |

**Selected Review Quotes (for testimonials section):**

- "Very tasty pastries, a great atmosphere, and friendly staff."
- "Great great service and amazing coffee and food."
- "The owner pays a lot of attention to the high quality of the products."
- "First off the food is here is absolutely fabulous. I've had the cinnamon roll and the croissant and both are special in their own unique ways." — Mark Hayes (5 stars)
- "Solid bakery cafe." — Lewis Letteroff (4 stars)

---

## 4. Tech Stack

This is a **vanilla static site**. No framework, no build step, no server required.

### Core

| Layer | Technology |
|---|---|
| **Markup** | HTML5 (semantic elements) |
| **Styling** | CSS3 (custom properties, flexbox, grid) |
| **Scripting** | Vanilla JavaScript (ES6+) |
| **Fonts** | Google Fonts (Playfair Display + Inter) or self-hosted |
| **Icons** | Remix Icon (CDN) or Font Awesome |
| **Deployment** | Static hosting (GitHub Pages / Netlify / Vercel) |

### External Libraries (CDN — Minimal)

| Library | Purpose | CDN |
|---|---|---|
| **AOS.js** | Scroll-triggered animations | `https://unpkg.com/aos@2.3.1/dist/aos.css` + JS |
| **GSAP** | Hero entrance animations, smooth scroll | `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js` |
| **GSAP ScrollTrigger** | Scroll-linked animations | `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js` |
| **Google Maps Embed** | Location map | Google Maps Embed API (free, no key needed for embed) |

### No Build Step Required

```
Open index.html in a browser → it works.
```

### Why No Framework?

- The site is a single page with static content
- No dynamic data fetching or state management needed
- Fastest possible load times
- Easy for anyone to edit (just change the HTML)
- No npm, no Webpack, no Node.js needed
- Simple to deploy anywhere

---

## 5. Architecture & File Structure

```
sweetsalt-website/
│
├── CLAUDE.md                        ← This file (project brain)
│
├── index.html                       ← Single page — all 8 sections live here
│
├── assets/
│   ├── css/
│   │   └── style.css                ← ✏️ PRIMARY STYLESHEET
│   │
│   ├── js/
│   │   └── main.js                  ← ✏️ PRIMARY JS (scroll, animations, nav)
│   │
│   └── images/
│       ├── logo/
│       │   ├── logo.png             ← Sweet & Salt logo (from Instagram)
│       │   └── favicon.ico          ← Browser tab icon
│       ├── hero/
│       │   └── hero-bg.jpg          ← Hero background image
│       ├── about/
│       │   └── about.jpg            ← Owner/interior photo
│       ├── gallery/
│       │   ├── gallery-1.jpg        ← Food photo 1
│       │   ├── gallery-2.jpg        ← Food photo 2
│       │   ├── gallery-3.jpg        ← Food photo 3
│       │   ├── gallery-4.jpg        ← Food photo 4
│       │   ├── gallery-5.jpg        ← Food photo 5
│       │   └── gallery-6.jpg        ← Food photo 6
│       ├── catering/
│       │   └── catering.jpg         ← Catering service photo
│       └── reviews/
│           ├── reviewer-1.jpg       ← Reviewer photo (optional)
│           └── reviewer-2.jpg       ← Reviewer photo (optional)
│
└── docs/
    └── image-requirements.md        ← Detailed list of images needed
```

### Key Rule: Single Page Architecture

Everything lives in **one `index.html`** file. Each section is a clearly commented `<section>` block:

```html
<!-- =============================================
     SECTION 1: NAVIGATION + HERO
     ============================================= -->
<section id="hero">...</section>

<!-- =============================================
     SECTION 2: ABOUT
     ============================================= -->
<section id="about">...</section>

<!-- =============================================
     SECTION 3: MENU
     ============================================= -->
<section id="menu">...</section>
```

---

## 6. Design System

### Brand Color Palette

Derived from the bakery's existing Instagram branding (cream/brown/beige logo with coffee cup).

| Role | Variable | Hex | Usage |
|---|---|---|---|
| Primary (Espresso) | `--color-primary` | `#2C1810` | Navbar, headings, footer bg |
| Secondary (Warm Brown) | `--color-secondary` | `#4A2C2A` | Section backgrounds, accents |
| Accent (Gold) | `--color-accent` | `#C8956C` | Buttons, highlights, borders, CTAs |
| Cream | `--color-cream` | `#F5E6D3` | Body background, card backgrounds |
| Light Beige | `--color-beige` | `#E8D5C4` | Alternate section backgrounds |
| White | `--color-white` | `#FFFDF9` | Text on dark bg, clean sections |
| Text Dark | `--color-text` | `#1A1A1A` | Body text |
| Text Muted | `--color-text-muted` | `#6B5B4E` | Subtitles, descriptions |
| Border | `--color-border` | `#D4C4B0` | Dividers, card outlines |

### Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Headings | Playfair Display | 700 | Variable |
| Body / UI | Inter | 400, 500, 600 | 16px base |
| Logo Text | Matches brand (may use custom or Playfair) | — | — |
| Section Title | Playfair Display | 700 | 48px desktop / 32px mobile |
| Section Subtitle | Inter | 400 | 18px |
| Body Text | Inter | 400 | 16px |
| Nav Links | Inter | 500 | 15px |
| Menu Item Name | Inter | 600 | 18px |
| Menu Price | Inter | 500 | 16px |

### Spacing System

| Token | Value | Usage |
|---|---|---|
| `--space-xs` | 8px | Inline gaps |
| `--space-sm` | 16px | Component internal padding |
| `--space-md` | 24px | Card padding |
| `--space-lg` | 48px | Between components |
| `--space-xl` | 80px | Section padding top/bottom |
| `--space-xxl` | 120px | Hero section padding |

### UI Style: "Warm Glassmorphism"

**Inspiration:** PAYZO (SaaS glassmorphism) + Brevela (soft gradients, floating cards) — adapted for warm bakery tones.

The site uses a **glassmorphism** design language throughout — frosted glass cards with `backdrop-filter: blur()`, semi-transparent backgrounds, and subtle glass borders. Unlike cold SaaS glassmorphism, we use Sweet&Salt's warm espresso/cream/gold palette to create a premium yet cozy feel.

**Glass Design Tokens:**

| Token | Value | Usage |
|---|---|---|
| `--glass-bg` | `rgba(255, 253, 249, 0.25)` | Glass cards on dark backgrounds |
| `--glass-bg-strong` | `rgba(255, 253, 249, 0.45)` | Glass cards on light backgrounds |
| `--glass-border` | `rgba(255, 253, 249, 0.35)` | Glass edge borders |
| `--glass-shadow` | `0 8px 32px rgba(44, 24, 16, 0.15)` | Depth shadows |
| `--glass-blur` | `blur(16px)` | Standard frosted glass |
| `--glass-blur-strong` | `blur(24px)` | Heavy frost (hero floating cards) |

**Section Alternation Pattern:** Light (cream) → Dark (espresso) sections for dramatic contrast.

**Animation Stack:**
- AOS.js for scroll-triggered fade/slide animations
- CSS transitions for hover effects (lift, glow, scale)
- CSS keyframe animations for hero load, floating cards, gradient orbs
- GSAP (optional) for more advanced hero entrance animations

**UI References:**
- [PAYZO](https://dribbble.com/tags/glassmorphism) — Glass card style, frosted navbar, dark sections
- Brevela — Soft gradients, generous whitespace, floating UI elements
- [Dribbble: Glassmorphism Food Website](https://dribbble.com/search/glassmorphism-food-website) — Food + glass aesthetic

### Component Patterns

| Component | Description |
|---|---|
| **Navbar** | Glassmorphic — semi-transparent cream, `backdrop-filter: blur(20px)`, fixed top, logo left, links center, CTA right |
| **Buttons (Primary)** | Gold bg `#C8956C`, white text, rounded-full (50px radius), shadow glow, hover lift |
| **Buttons (Glass)** | Semi-transparent bg, glass border, white text, blur backdrop, hover brighten |
| **Section Layout** | Full-width, max-width 1200px content, centered, 100px top/bottom padding |
| **Glass Cards (Light)** | `rgba(255,253,249,0.45)` bg, blur(16px), 1px glass border, 24px radius, hover lift + gold accent line |
| **Glass Cards (Dark)** | `rgba(255,255,255,0.06)` bg, blur(12px), 1px glass border, 16px radius, hover brighten |
| **Menu Items** | Glass card rows: item name + description left, price right, hover slide |
| **Gallery Grid** | CSS Grid, 3 columns desktop, glass overlay captions on hover |
| **Review Cards** | Dark glass cards, star ratings, reviewer avatar, hover lift |
| **Floating Cards** | Positioned glass info cards on hero (rating, hours) |
| **Gradient Orbs** | Decorative radial gradients on dark sections for depth |
| **Dividers** | Section transitions use bg color change, no explicit divider lines |

### Responsive Breakpoints

| Breakpoint | Target |
|---|---|
| `320px` | Small mobile |
| `480px` | Mobile |
| `768px` | Tablet |
| `1024px` | Small desktop |
| `1200px` | Desktop (max-width container) |
| `1440px+` | Large screens |

---

## 7. Section-by-Section Breakdown

### Section 1 · Navigation Bar

**Position:** Fixed at top of page
**Behavior:** Transparent on hero → solid cream/espresso bg on scroll
**Layout:**
- Left: Logo (Sweet & Salt image logo)
- Center: Nav links — Home | About | Menu | Gallery | Catering | Reviews | Contact
- Right: "Order Online" CTA button (gold, links to Toast)
- Mobile: Hamburger menu → slide-out nav drawer
**Scroll behavior:** Show/hide on scroll direction (smart sticky)

### Section 2 · Hero

**Layout:** Full viewport height, background image with dark overlay
**Content:**
- Logo or brand name as large text
- Tagline: "Artisan Bakery · Fresh Pastries & Custom Desserts"
- Subtitle: "European-inspired cafe in the heart of Lincoln Park, Chicago"
- Two CTA buttons: "View Menu" (scrolls to menu) + "Order Online" (Toast link)
**Effects:** Subtle parallax on background image, fade-in text animation on load

### Section 3 · About Us

**Layout:** Two columns — image left, text right (stacks on mobile)
**Content:**
- Section title: "Our Story"
- About text describing the European inspiration, Parisian patisseries and Viennese konditorei influence, artisan approach, made-from-scratch philosophy
- Mention of the owner's attention to quality (from reviews)
- Highlight: "Always fresh. Always from scratch."
**Image:** Owner photo or beautiful interior shot

### Section 4 · Menu

**Layout:** Tabbed or accordion categories, each showing items with prices
**Categories (14 from Grubhub — grouped into logical display groups):**

| Display Group | Grubhub Categories Included |
|---|---|
| **Coffee & Espresso** | Espresso Drinks, Coffee Drinks |
| **Signature Drinks** | Signature Drinks, Signature |
| **Teas** | Teas |
| **Breakfast** | All Day Breakfast |
| **Sandwiches & Entrees** | Sandwiches, Entrees, Salad, Soup of the Day |
| **Pastries** | Pastries |
| **Custom Cakes & Desserts** | Custom Cakes, Gourmet Desserts, Regular |

**Item display:** Name · · · · · · Price (dot leader pattern)
**Footer CTA:** "View Full Menu & Order" → Toast link

### Section 5 · Gallery

**Layout:** Masonry or CSS grid (3 columns desktop, 2 tablet, 1 mobile)
**Content:** 6–8 hand-picked food photos from Instagram/Google
**Interaction:** Click to enlarge in a lightbox/modal
**Filter (optional):** All | Pastries | Drinks | Cakes | Food

### Section 6 · Catering

**Layout:** Image left/right with text
**Content:**
- Section title: "Catering Service"
- Description: "Elevate your next party with handcrafted meals, buffet service, and stress-free catering from local experts."
- What's included: custom menus, dessert platters, breakfast spreads, event catering
- CTA: "Inquire About Catering" → mailto or phone link
**Image:** Catering setup or party spread photo

### Section 7 · Reviews / Testimonials

**Layout:** Card slider or grid (3 cards visible on desktop)
**Content:** 3–5 real Google reviews with:
- Star rating (displayed as gold stars)
- Review quote (truncated or full)
- Reviewer name
- "via Google Reviews" attribution
**Data source:** Manually copied from Google Reviews (already collected above)

### Section 8 · Location & Hours + Contact

**Layout:** Two columns — info left, map right
**Left column:**
- Section title: "Visit Us"
- Address: 2413 N Clark St, Chicago, IL 60614
- Phone: (248) 752-7367 (click-to-call on mobile)
- Hours table (Mon–Sun)
- Instagram link
- "Order Online" button → Toast
**Right column:**
- Embedded Google Map (iframe)

### Section 9 · Footer

**Layout:** Full-width dark bg (espresso color)
**Content:**
- Logo (small)
- Quick nav links
- Social media links (Instagram)
- Contact info (phone, address)
- Copyright: "© 2026 Sweet&Salt Cafe Bakery LLC. All rights reserved."
- "Website by Haseeb" credit (optional)

---

## 8. Menu Data

Complete menu data gathered from Grubhub, to be displayed on the website.

### Espresso Drinks

| Item | Price |
|---|---|
| Espresso | $3.90 |
| Latte | $5.25 |
| Cappuccino | $4.95 |
| Cold Brew | $4.50 |
| Matcha Latte | $6.35 |
| Cortado | $4.20 |
| Flat White | $4.60 |

### Signature Drinks

| Item | Description | Price |
|---|---|---|
| Matcha/Pistachio Latte | Vanilla, milk, matcha, pistachio cream, white chocolate, whipped cream, pistachio nuts | $6.15 |
| Orange Espresso Tonic | Espresso, orange syrup, Schweppes tonic | $6.60 |
| Mango Matcha Latte (Iced) | Mango pulp, matcha, steamed milk | $6.90 |
| Strawberry Matcha Latte (Iced) | — | $7.10 |
| Chai Latte | — | $4.90 |
| Apple Spice Latte | — | $6.50 |
| Apple Spice Cold Brew | — | $6.00 |
| Orange Mocha Latte | — | $6.50 |

### Teas

*(Items to be confirmed — category exists on Grubhub)*

### All Day Breakfast

| Item | Price |
|---|---|
| Quiche | $9.79 |
| Salmon Avocado Toast Sandwich | $19.25 |
| *(Additional items to be confirmed)* | — |

### Salads

| Item | Price |
|---|---|
| Caesar Salad | $15.95 |
| *(Additional items to be confirmed)* | — |

### Entrees

| Item | Price |
|---|---|
| Angus Beef Burger | $19.25 |
| Lasagna | *(price TBD)* |
| *(Additional items to be confirmed)* | — |

### Pastries

| Item | Price |
|---|---|
| Croissant | $6.49 |
| Almond Croissant | *(price TBD)* |
| Cinnamon Roll | *(price TBD)* |
| Pain au Chocolat | *(price TBD)* |
| Chocolate Cookie | *(price TBD)* |
| *(Additional items to be confirmed)* | — |

### Sandwiches

| Item | Price |
|---|---|
| Prosciutto Croissant | $19.25 |
| *(Additional items to be confirmed)* | — |

### Soup of the Day

*(Rotating — listed as category on Grubhub)*

### Custom Cakes

*(Made to order — inquiry-based, featured in Instagram highlights)*

### Gourmet Desserts

| Item | Price |
|---|---|
| Oreo Cheesecake | *(price TBD)* |
| Sachertorte | *(price TBD)* |
| *(Additional European-style desserts)* | — |

> **Note:** Some prices are TBD. For the website, we will display confirmed prices and use "Market price" or "Ask us" for items without confirmed prices. The "View Full Menu" CTA will link to Toast for the complete and up-to-date menu.

---

## 9. Content & Image Requirements

### Images Needed (Client to Provide)

| # | Image | Spec | Usage | Source Suggestion |
|---|---|---|---|---|
| 1 | **Logo** | PNG with transparent bg, min 500px wide | Navbar, footer, favicon | From Instagram profile |
| 2 | **Hero Background** | 1920×1080px min, landscape | Hero section bg | Storefront or pastry display |
| 3 | **About Photo** | 800×600px min | About section | Owner/baker photo or interior |
| 4 | **Gallery 1** | 800×800px (square) | Gallery grid | Croissant close-up |
| 5 | **Gallery 2** | 800×800px | Gallery grid | Latte art |
| 6 | **Gallery 3** | 800×800px | Gallery grid | Custom cake |
| 7 | **Gallery 4** | 800×800px | Gallery grid | Breakfast plate |
| 8 | **Gallery 5** | 800×800px | Gallery grid | Interior/ambiance |
| 9 | **Gallery 6** | 800×800px | Gallery grid | Dessert display |
| 10 | **Catering Photo** | 1200×600px, landscape | Catering section | Catering setup or spread |

### Image Optimization Rules

- All JPEGs: ≤200KB (compress before adding)
- All PNGs: ≤100KB
- Use WebP format where possible for better compression
- Hero image: may be up to 400KB given its full-screen display
- Gallery images: consistent aspect ratio (square preferred)
- All images must have descriptive `alt` text

### Text Content Status

| Content | Status | Source |
|---|---|---|
| Business name & tagline | ✅ Ready | Instagram bio |
| About us text | ⏳ To be written | Based on research (European inspiration, artisan, scratch-made) |
| Menu items & prices | ✅ Partially ready | Grubhub (some prices TBD) |
| Review quotes | ✅ Ready | Google Reviews (5 quotes collected) |
| Catering description | ✅ Ready | Instagram catering post |
| Hours & contact | ✅ Ready | Google Maps |
| Social links | ✅ Ready | Instagram: @sweetsaltcafebakery |

---

## 10. Development Phases

### Phase 0 — Planning & Research ✅ COMPLETE

- [x] Research bakery on Google Maps, Instagram, Grubhub
- [x] Gather menu, reviews, hours, branding details
- [x] Define website sections and structure
- [x] Create CLAUDE.md project brain

### Phase 1 — Project Setup

- [ ] Finalize folder structure
- [ ] Create base `index.html` with semantic HTML skeleton
- [ ] Create `style.css` with CSS variables and reset
- [ ] Create `main.js` with smooth scroll and nav logic
- [ ] Add Google Fonts (Playfair Display + Inter)
- [ ] Add Remix Icon CDN link
- [ ] Add AOS.js CDN link

### Phase 2 — Build All Sections

- [ ] Build Navigation Bar (fixed, smart scroll, mobile hamburger)
- [ ] Build Hero section (full viewport, overlay, CTAs)
- [ ] Build About Us section (two-column, image + text)
- [ ] Build Menu section (tabbed categories, item rows)
- [ ] Build Gallery section (CSS grid, lightbox)
- [ ] Build Catering section (text + image, CTA)
- [ ] Build Reviews section (review cards, star ratings)
- [ ] Build Location & Hours section (info + embedded map)
- [ ] Build Footer (dark bg, logo, links, copyright)

### Phase 3 — Polish & Interactions

- [ ] Add AOS scroll animations to all sections
- [ ] Implement smart sticky navbar (show/hide on scroll)
- [ ] Add hover effects on buttons, cards, gallery items
- [ ] Implement lightbox for gallery images
- [ ] Add menu category tab switching (JS)
- [ ] Ensure smooth scroll for all nav links
- [ ] Add page load animation

### Phase 4 — Responsive & QA

- [ ] Test at 320px (small mobile)
- [ ] Test at 480px (mobile)
- [ ] Test at 768px (tablet)
- [ ] Test at 1024px (small desktop)
- [ ] Test at 1440px (large desktop)
- [ ] Cross-browser: Chrome, Firefox, Safari, Edge
- [ ] Test all links (Toast ordering, phone, Instagram, map)
- [ ] Test click-to-call on mobile
- [ ] Lighthouse audit (Performance, Accessibility, SEO)
- [ ] Remove all placeholder text and images
- [ ] Verify no lorem ipsum or dummy content remains

### Phase 5 — Content Swap & Deployment

- [ ] Swap placeholder images with real client photos
- [ ] Final review of all text content
- [ ] Update `<title>`, meta description, Open Graph tags
- [ ] Add favicon
- [ ] Choose hosting and deploy
- [ ] Share live URL with client

---

## 11. Current Status

```
Phase 0 — Planning & Research:   ✅ COMPLETE
Phase 1 — Project Setup:         🔄 IN PROGRESS
Phase 2 — Build All Sections:    🔄 IN PROGRESS
Phase 3 — Polish & Interactions: ⏸️ NOT STARTED
Phase 4 — Responsive & QA:       ⏸️ NOT STARTED
Phase 5 — Content & Deployment:  ⏸️ NOT STARTED
```

**UI Direction:** Warm Glassmorphism (PAYZO + Brevela inspired, adapted for bakery)
**Next step:** Building all sections with glassmorphism treatment

---

## 12. Decisions & Rules

### Decisions Made

| Decision | Choice | Reason |
|---|---|---|
| Site type | Static HTML/CSS/JS (no framework) | Simple, fast, easy to edit, no server needed |
| Page structure | Single page (scroll) | Modern, clean, works great for bakeries |
| Online ordering | Redirect to Toast | Client already has a working ordering system |
| Brand colors | Match existing Instagram/Google branding | Consistency with the bakery's established identity |
| Font pairing | Playfair Display (headings) + Inter (body) | Elegant + clean readability, bakery-appropriate |
| Image source | Client hand-picks from Instagram/Google | Real, authentic photos of their actual products |
| Reviews source | Google Reviews (manually copied) | Real social proof, no API dependency |
| Map | Google Maps embed (iframe) | Free, no API key needed for basic embed |
| Animations | AOS.js (CDN) | Lightweight, easy, scroll-triggered |
| Menu data | Hardcoded in HTML | Static content, easy to update, no API needed |
| CSS approach | Custom CSS (no Bootstrap, no Tailwind) | Full design control, smaller file size |

### Rules for Development

1. **Single file architecture** — All sections live in one `index.html`. No multi-page routing.
2. **CSS custom properties for all colors** — Never hardcode hex values in component styles. Always use `var(--color-xxx)`.
3. **Mobile-first CSS** — Write base styles for mobile, then use `min-width` media queries for larger screens.
4. **Semantic HTML** — Use `<nav>`, `<header>`, `<main>`, `<section>`, `<article>`, `<footer>` appropriately.
5. **Comment every section** — Each `<section>` block starts with a clearly labelled HTML comment.
6. **No placeholder text at launch** — Search for "Lorem ipsum", "placeholder", "TODO", "TBD" before deploying.
7. **Images must be optimised** — Compress all images before adding to `assets/images/`.
8. **Section IDs must match nav links** — If nav has `href="#menu"`, the section must have `id="menu"`.
9. **External links open in new tab** — All links leaving the site (Toast, Instagram, Google Maps) use `target="_blank" rel="noopener noreferrer"`.
10. **Accessibility basics** — All images have `alt` text, sufficient color contrast, keyboard-navigable.
11. **No JavaScript required for core content** — The site must be readable and functional with JS disabled (progressive enhancement). JS only adds animations and interactivity.
12. **Keep CSS under 500 lines if possible** — Use efficient selectors, avoid redundancy.
13. **Keep JS under 200 lines** — Minimal JS for scroll behavior, menu tabs, and lightbox.
14. **No CDN dependencies for critical rendering** — Fonts and core styles must work without third-party CDNs (except nice-to-have animations).

---

## 13. SEO & Meta Tags

### Meta Tags to Include

```html
<title>Sweet & Salt Cafe Bakery | Artisan Bakery in Lincoln Park, Chicago</title>
<meta name="description" content="European-inspired artisan bakery in Lincoln Park, Chicago. Fresh pastries, custom cakes, signature lattes, and all-day breakfast. Order online for pickup or delivery.">
<meta name="keywords" content="bakery, cafe, Chicago, Lincoln Park, pastries, croissants, custom cakes, coffee, latte, breakfast, catering">
<meta name="author" content="Sweet&Salt Cafe Bakery LLC">

<!-- Open Graph -->
<meta property="og:title" content="Sweet & Salt Cafe Bakery | Artisan Bakery in Chicago">
<meta property="og:description" content="Fresh pastries, custom cakes, and signature drinks in Lincoln Park.">
<meta property="og:image" content="[hero image URL]">
<meta property="og:url" content="[website URL]">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Sweet & Salt Cafe Bakery">
<meta name="twitter:description" content="Artisan bakery in Lincoln Park, Chicago">
```

### Schema.org Structured Data (Local Business)

```json
{
  "@context": "https://schema.org",
  "@type": "Bakery",
  "name": "Sweet&Salt Cafe Bakery LLC",
  "image": "[logo URL]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "2413 N Clark St",
    "addressLocality": "Chicago",
    "addressRegion": "IL",
    "postalCode": "60614",
    "addressCountry": "US"
  },
  "telephone": "+1-248-752-7367",
  "priceRange": "$$",
  "servesCuisine": ["Bakery", "Cafe", "European", "American"],
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Monday", "opens": "08:00", "closes": "19:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Wednesday", "opens": "08:00", "closes": "19:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Thursday", "opens": "08:00", "closes": "19:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Friday", "opens": "08:00", "closes": "19:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Saturday", "opens": "08:00", "closes": "19:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Sunday", "opens": "08:00", "closes": "19:00" }
  ]
}
```

---

## 14. Third-Party Integrations

| Integration | Type | Details |
|---|---|---|
| **Toast** | Link redirect | "Order Online" buttons → `https://www.toasttab.com/local/order/sweet-salt-cafe-bakery-2413-2415-north-clark-street` |
| **Google Maps** | Embed iframe | Location section, no API key needed |
| **Instagram** | Link only | Footer/social links → `https://www.instagram.com/sweetsaltcafebakery/` |
| **Phone** | `tel:` link | `tel:+12487527367` for click-to-call |
| **Google Fonts** | CDN | Playfair Display + Inter |
| **AOS.js** | CDN | Scroll animations |
| **Remix Icon** | CDN | Icon font for UI elements |

---

## 15. Commands Reference

```bash
# Serve locally (Python)
python3 -m http.server 8080
# Then visit: http://localhost:8080

# Serve locally (Node.js)
npx serve .

# Deploy to Netlify (drag and drop at netlify.com/drop)
# OR via CLI:
npx netlify-cli deploy --prod --dir .

# Deploy to GitHub Pages
git init
git add .
git commit -m "Initial Sweet&Salt website build"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
# Then enable GitHub Pages in repo settings

# Optimise images (ImageMagick)
magick convert hero.jpg -resize 1920x -quality 85 assets/images/hero/hero-bg.jpg
magick convert gallery.jpg -resize 800x800 -quality 80 assets/images/gallery/gallery-1.jpg
```

---

*Last updated: February 27, 2026 · Maintained by Haseeb*
