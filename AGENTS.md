# AI Agent Instructions — Stone Heritage Mukteshwar Website

Website: https://thestoneheritage.in · Built and maintained by GrowGuest.

Full project rules for this repo are in `.agents/AGENTS.md`.

## GrowGuest standard: read first (added 2026-11-16)

1. Client profile: `D:\AI-Skills-Vault\shared-context\client-profiles\stone-heritage-mukteshwar.md`. This is the ground truth for name, address, phone, Maps ID, rooms and offers. If the profile and the website disagree, the profile wins. Ask before changing either.
2. Project rules: `.agents/AGENTS.md` (full project rules: stack, schema, SEO, keywords).
3. `STATE.md`: where the last session stopped and what is open.
4. `DESIGN.md`, then `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/SEO_MARKETING.md`, `docs/TESTING.md`.

### Facts that must never be wrong
- Name: Stone Heritage Mukteshwar - Luxury Heritage Homestay
- Address: Bhowali Dhanachuli Rd, South Gola Range, Mukteshwar, Uttarakhand 263138
- WhatsApp / booking phone: +91-9027844424
- Google Maps CID: `5074157692820223333`
- Booking engine: https://booking.thestoneheritage.in
- Check-in 1:00 PM · Check-out 11:00 AM
- Kitchen: 100% pure vegetarian
- Direct perks: save 20% direct, ₹0 pet fee
- Total room count: 7 rooms (9 bookable configurations): Brass, Copper, Vintage Stone, Iron, Cedar (QUEEN bed, never King), Stonewood Family Retreat, Stone and Story, Himalayan Workation, Stone Cottage Room / Sunset Heritage Cottage
- Blog author: Akash (co-authors Akash, Harsh, Priyanka). Never Bisht or Kuldeep.
- GTM container: GTM-WDVGR88X
- Never invent prices, reviews, ratings, awards or amenities. Write `[TODO: ...]` and ask.

### Where facts live in this code
Main data is in `src/data/hotelData.ts` (with `galleryImages.ts`, `testimonials.ts` and `metadata.json`). The phone number is ALSO typed into 12+ components (`Navbar.tsx`, `Footer.astro`, `HeroSection.tsx`, `BookingWidget.tsx`, `FloatingWhatsAppButton.astro` and others). When a fact changes, search the whole `src` folder.

### Session rules
- Start every session by reading the client profile, this file and `STATE.md`.
- Edit local files only. Swapneel commits, pushes and deploys.
- Before saying "done": run the checks in `docs/TESTING.md`, then update `STATE.md` with what changed, what was tested and what was NOT tested.
