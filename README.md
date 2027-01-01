<div align="center">

<img src="public/gnuma-logo-dark.webp" alt="GharNuma — Har Ghar Apna Ghar" width="420" />

### Your dedicated 24/7 Airbnb guest support team.
*Never miss a guest message again.*

![React](https://img.shields.io/badge/React-19-0B3D2A?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7-0B3D2A?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-0F5A38?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-0F5A38?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-15-B08D5B?logo=framer&logoColor=white)

</div>

---

## About

**GharNuma** is the marketing website for an independent Airbnb co-hosting and guest-support service. It presents what the team does, how it works, what it costs, and sends interested hosts straight to WhatsApp.

It is a fast, single-page site with a green-and-tan theme taken from the GharNuma logo, subtle motion, and a layout that works from phones to wide desktops.

## Sections

| Section | What it shows |
|---|---|
| **Hero** | Full-screen banner with the headline, a "How it works" link and key stats. The navbar floats over it and detaches into a rounded bar on scroll. |
| **What We Do** | The four core services, a support-team photo and the response-time stats. |
| **How We Work** | A four-step walkthrough of getting started. |
| **Pricing** | A single fixed plan (Rs. 5,000 per property per month) with the full list of what is included. |
| **Testimonials** | Host reviews in a swipeable carousel on mobile and a grid on desktop. |
| **Get Started** | A closing call to action with a welcome photo and a WhatsApp link. |
| **Footer** | Logo, navigation and the Airbnb non-affiliation disclaimer. |

## Tech stack

- **[React 19](https://react.dev)** with **TypeScript**
- **[Vite](https://vitejs.dev)** for dev server and builds
- **[Tailwind CSS 4](https://tailwindcss.com)** with a custom theme (`src/index.css`)
- **[Framer Motion](https://www.framer.com/motion/)** for load, scroll and hover animations, with reduced-motion support
- **[Lucide](https://lucide.dev)** icons and **Fontsource** fonts (Manrope, Inter, Doto)
- All photos are **WebP**

## Getting started

You need [Node.js](https://nodejs.org) 20 or newer.

```bash
git clone https://github.com/Devoric/gharnuma.git
cd gharnuma
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Type-check and create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

> **Note:** this repository uses the **SHA-256** Git object format. Use a recent Git version to clone and push.

## Customizing the site

Most changes are one small edit in a single file.

| I want to change… | Edit |
|---|---|
| The WhatsApp number or the pre-filled message | [`src/config/site.ts`](src/config/site.ts) |
| Social media links | `SOCIAL_LINKS` in [`src/config/site.ts`](src/config/site.ts) |
| Price, plan name or the included features | [`src/data/pricing.ts`](src/data/pricing.ts) |
| Testimonials (name, city, quote, photo) | [`src/data/testimonials.ts`](src/data/testimonials.ts) |
| Navigation links | [`src/data/nav.ts`](src/data/nav.ts) |
| Brand colors | `@theme` block in [`src/index.css`](src/index.css) |
| Logos and favicon | `public/` (`gnuma-logo-light.webp`, `gnuma-logo-dark.webp`, `favicon.webp`) |
| Hero background | `src/assets/photos/hero.webp` |

The WhatsApp number must be digits only with the country code, for example `923444344448`.

### Color palette

| Role | Color | Hex |
|---|---|---|
| Primary (forest green) | ![#0B3D2A](https://placehold.co/16x16/0B3D2A/0B3D2A.png) | `#0B3D2A` |
| Deep background | ![#06241A](https://placehold.co/16x16/06241A/06241A.png) | `#06241A` |
| Accent green | ![#0F5A38](https://placehold.co/16x16/0F5A38/0F5A38.png) | `#0F5A38` |
| Tan (tertiary) | ![#B08D5B](https://placehold.co/16x16/B08D5B/B08D5B.png) | `#B08D5B` |
| Page cream | ![#F7F5EC](https://placehold.co/16x16/F7F5EC/F7F5EC.png) | `#F7F5EC` |

## Project structure

```text
gharnuma/
├── public/                 # Logos, favicon and original images
├── src/
│   ├── assets/             # Bundled photos, avatars and texture
│   ├── components/         # Navbar, Hero, Pricing, Testimonials, Footer, …
│   ├── config/site.ts      # WhatsApp number, message and social links
│   ├── data/               # Pricing, testimonials and navigation content
│   ├── App.tsx             # Page composition
│   ├── index.css           # Tailwind theme and global styles
│   └── main.tsx
├── index.html
└── vite.config.ts
```

## Deployment

`npm run build` outputs a static site to `dist/`. Upload that folder to any static host, such as Netlify, Vercel, Cloudflare Pages or GitHub Pages. No server or environment variables are needed.

## Before going live

- [ ] Confirm the WhatsApp number in `src/config/site.ts`.
- [ ] Replace the sample testimonials and illustrated avatars with real, approved reviews and photos.
- [ ] Add your real social media links.
- [ ] Double-check the pricing and the list of included services.

## Disclaimer

GharNuma is an independent co-hosting service and is not officially affiliated with, endorsed by or sponsored by Airbnb.
