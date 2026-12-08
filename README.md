Phase 2 of the production-ready CurtXShop build: a cinematic, responsive Next.js store with a glassmorphism commerce system and a data-visualization-inspired category dashboard.

## Run locally

```bash
npm install
npm install
npm run dev
```
```

Then open `http://localhost:3000`.

Production check:

```bash
npm run build
npm run start
```

## What is here

- Next.js App Router + TypeScript + Tailwind CSS.
- Latest supplied CurtXShop cinematic video is now installed as the home hero: native 3840×2160 desktop MP4, 1920×1080 fallback/WebM, 960×540 mobile MP4, and matching poster. All autoplay variants are muted and audio-free.
- Full-screen muted looping hero with poster fallback, cinematic letterbox reveal, grain, vignette, loading countdown, and scroll cue.
- Glass header/navigation and colorful glass category rail connect Home, Shop, Categories, Story, and Contact routes.
- Home now includes a fixed glass quick-contact rail for WhatsApp, Facebook, and phone, a playful Shop by category grid, a golden offer spotlight, a responsive product montage with selectable frames, and a glass “Why CurtXShop?” benefits strip. The new sections live in `components/home-experience-sections.tsx` and read from the same persisted admin catalog as the product grid.
- `/categories` uses a dark green monitoring-dashboard mood with a responsive globe field, live-style metrics, category tabs, query-linked channel selection, and product links.
- Framer Motion text and modal transitions, GSAP ScrollTrigger scene reveals, and Lenis smooth scrolling.
- Theatre mode, Bangla/English-ready copy switch, custom pointer ring, responsive menu, product quick-view, 3D tilt, and persisted Zustand cart count.
- Professional member flow: `/auth/sign-in`, `/auth/sign-up`, `/auth/forgot-password`, and `/account` with profile, order history, watchlist, addresses, and sign out. The demo session persists locally through Zustand and is intentionally backend-ready.
- `/admin` control room with storefront KPIs, product CRUD, inventory/status management, order status handling, customer directory, search, operational toggles, and resettable mock data. Admin changes persist locally and the Shop/Home/Category surfaces read the managed catalog.
- `/admin/login` is a protected administrator entry point. Credentials are checked server-side, an eight-hour signed `httpOnly` cookie is issued, `proxy.ts` blocks unauthenticated `/admin/*` access, and the control room includes a working sign-out action.
- Product creation now supports an optimized local image upload with preview or a pasted image URL; the saved image is reused by storefront product cards and category listings.
- Mock product data is isolated in `lib/mock-data.ts` so it can be replaced by a JSON/CMS/Shopify source in the next phase.
- Payment environment placeholders are in `.env.example` for Stripe, SSLCommerz, and bKash.
- Quick-contact values are configurable through `NEXT_PUBLIC_WHATSAPP_NUMBER`, `NEXT_PUBLIC_FACEBOOK_URL`, `NEXT_PUBLIC_PHONE_NUMBER`, and `NEXT_PUBLIC_PHONE_LABEL` in `.env.local`.

## Replace before launch

1. Replace `public/assets/brand-logo.jpg` and `brand-lockup.jpg` with final transparent logo exports if available.
2. Replace `public/assets/hero.mp4`, `hero.webm`, `hero-poster.jpg`, and `hero-mobile.mp4` with final optimized exports.
3. Replace mock products and prices in `lib/mock-data.ts` with CMS/store data.
4. Wire real cart line items and the checkout API to the payment keys in `.env.local`.
5. Add the final Bangla translations and preferred Hind Siliguri/Noto Sans Bengali font.
6. Replace the local demo auth store in `store/auth-store.ts` with Auth.js, Supabase, Firebase, or your own server auth before production. Never store or validate real passwords in the client.
7. Set strong production values for `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `ADMIN_SESSION_SECRET`; production login is disabled if these are missing.
8. Replace `store/admin-store.ts` with authenticated API/CMS calls before production; the current admin catalog/order/customer state is a persisted browser demo.
9. Replace the demo quick-contact values in `.env.local` with CurtXShop's verified WhatsApp number, Facebook page, and phone number.
10. Configure your custom domain in the hosting provider, set `NEXT_PUBLIC_SITE_URL` to the HTTPS domain, and run `npm run build` before publishing.

## Next build sections

Production filter/search state, product detail routes, cart drawer, checkout, order-success unboxing, contact form API, analytics, structured product SEO, and full automated browser QA.
