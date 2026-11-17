# PRD — Stone Heritage Mukteshwar Website

STATUS: FINALIZED (retrofitted 2026-11-16 from the live site)

## 1. Goal
Direct bookings and WhatsApp/phone enquiries instead of OTA bookings.

## 2. Pages (live)
- /
- /mukteshwar-valley-resort/
- /stay/
- /experiences/
- /our-story/
- /contact/
- /gallery/
- /volunteer-work-exchange-mukteshwar/
- /blog/
- /testimonials/
- /privacy-policy/
- /terms-conditions/
- plus 11 blog posts under /blog/

## 3. Open Questions
- OPEN QUESTION: Confirm whether +91 79002 00563 (in the footer and schema) is a real second number. If not, remove it.
- OPEN QUESTION: Rate parity: Goibibo ₹941 vs official site ₹1,160 on Google Hotels (2026-11-15).
- OPEN QUESTION: Homepage H1 runs two phrases together ("Stone HeritageAn Authentic…").
- OPEN QUESTION: Remove `/search/` and `/sitemap/` from the sitemap; add `noindex` to `/search/`.
- OPEN QUESTION: Update review count 267 → 268.
- OPEN QUESTION: Move the phone number into `hotelData.ts` and have components read it from there.

## 4. Acceptance Criteria for Any Change
- All facts match the client profile.
- The checks in `docs/TESTING.md` pass.
- Changed pages checked at phone and desktop width.
