# Mujinzo — Restaurant Website

Six pages built on the visual language of your reference site, reworked for
an Asian-fusion robata restaurant: **Home, Menu, About, Contact &
Reservations, FAQ, Testimonials.**

## How to view it
Open `index.html` in a browser, or host the whole `mujinzo/` folder on any
static web host (Netlify, Vercel, GitHub Pages, S3, etc.) — every link is
relative, so it works from any subfolder too.

## What's included
- **Client-page interactivity** — dropdown nav, mobile menu, scroll reveals,
  drag-to-browse dish rows, 3D tilt cards on hover, FAQ accordion,
  auto-playing/pausable testimonial carousel, menu category filters.
- **Online reservation / booking** — a full form on `contact.html#reserve`
  with date/time/party-size, a live "seats filling up" indicator, inline
  validation, and a confirmation message. Also a general contact form.
- **Customer testimonials** — a carousel plus a review grid, with a
  "share your visit" form that posts new reviews to the page instantly.
- **3D design** — a real, draggable Three.js emblem on the homepage hero
  (lazy-loaded only when scrolled into view), plus CSS 3D tilt on every
  menu/dish card.
- **Speed optimization** — one shared CSS/JS file cached across all six
  pages, lazy-loaded images below the fold, Three.js only fetched when the
  hero is actually visible (and never on the other five pages), deferred
  scripts, `font-display: swap`, preconnects to font/CDN origins.
- **Mobile-friendly** — every page is responsive from small phones up,
  with a real mobile nav, touch-friendly tap targets, and touch support on
  the 3D emblem drag.
- **Accessibility & motion** — visible focus rings, `prefers-reduced-motion`
  respected everywhere, ARIA labels on interactive controls.

## Security — what's in place vs. what a real backend must add
This is a **static front end**. That caps how secure it can be on its own,
so please read this before launching it for real:

**Included here:**
- A `Content-Security-Policy` on every page, restricting scripts/styles to
  known origins and blocking framing (clickjacking) and inline script
  injection.
- `referrer-policy` set to `strict-origin-when-cross-origin`.
- Client-side input validation (patterns, length limits) on every form.
- Honeypot fields on all three forms to filter basic bots.
- Output is HTML-escaped before it's ever re-inserted into the page (the
  review list), reducing stored-XSS risk from user-typed review text.
- No inline `onclick`-style handlers — all JS lives in external files, so
  the CSP doesn't need to allow inline script execution.

**Not included, because it requires a real backend:**
- Actual reservation persistence. Right now the reservation and review
  forms save to the browser's `localStorage` on that one device — nothing
  is sent to a server, and nothing is visible to restaurant staff. To take
  real bookings you need a backend (or a booking service like OpenTable/
  Resy/SevenRooms/Tock embedded instead) that can validate, store, and
  email/SMS-confirm on the server side.
- HTTPS/HSTS, rate limiting, CSRF protection, and server-side re-validation
  of anything submitted — a browser can never be trusted to enforce these
  on its own; they must exist on whatever server ultimately receives form
  data.
- Spam/abuse filtering beyond the basic honeypot (e.g. real CAPTCHA or a
  managed form service) if you open these forms to the public internet.

## Content notes
Copy, dish names, prices, the founders' story, and the timeline are all
placeholder content written for this build — swap in your real menu,
hours, address, and story before launch. Photos are placeholder images
from picsum.photos; replace with real photography (with descriptive `alt`
text, which is already in place for every image).
