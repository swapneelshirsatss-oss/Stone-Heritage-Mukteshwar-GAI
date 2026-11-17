# TESTING — Stone Heritage Mukteshwar Website

Run before every deploy. Write results in `STATE.md`.

## Fact Check
- [ ] Cedar Room is shown as a Queen bed.
- [ ] Phone shows +91-9027844424 everywhere.
- [ ] No author named Bisht or Kuldeep.
- [ ] Address and Maps CID match the client profile.
- [ ] No `[TODO` text visible on any page.

## Pages
- [ ] Open the changed pages at phone width (375px) and desktop width. Nothing scrolls sideways.
- [ ] Call, WhatsApp and Book links work.

## SEO on Changed Pages
- [ ] Title ≤ ~60 characters, description ≤ ~155.
- [ ] One H1, canonical, OG image, alt text on every image.
- [ ] Schema passes https://search.google.com/test/rich-results

## After Deploy
- [ ] `robots.txt`, `sitemap.xml` and `llms.txt` load on the live domain.
- [ ] Submit changed URLs to IndexNow if the site has a script for it.
