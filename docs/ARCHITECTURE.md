# ARCHITECTURE — Stone Heritage Mukteshwar Website

Written 2026-11-16.

## Stack
Astro 5, React 19, Tailwind CSS v4, Pagefind search, TypeScript.

## Hosting & Deployment
Hostinger via GitHub Actions (FTP upload on push to `main`); `vercel.json` is also present.
Swapneel deploys. AI tools edit local files only.

## Commands
| Command | What it does |
|---|---|
| `npm run dev` | Preview on port 3000 |
| `npm run build` | Build to `dist/` and index search |
| `npm run preview` | Serve the build |
| `npm run indexnow` | Submit URLs to IndexNow |

## Where Facts Live
Main data is in `src/data/hotelData.ts` (with `galleryImages.ts`, `testimonials.ts` and `metadata.json`). The phone number is ALSO typed into 12+ components (`Navbar.tsx`, `Footer.astro`, `HeroSection.tsx`, `BookingWidget.tsx`, `FloatingWhatsAppButton.astro` and others). When a fact changes, search the whole `src` folder.

## Public Files for Search Engines
- `robots.txt`, `sitemap.xml`: keep them pointing at live pages only.
- `llms.txt`, `llms-full.txt`: AI-search fact sheets. Update them whenever a fact changes.
- IndexNow key file: leave it alone.
