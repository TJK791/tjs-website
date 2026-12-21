# TJ's Property Care LLC website (formerly TJ's Property Management)

Pure HTML/CSS/JS, no frameworks. Hosted on GitHub Pages at tjspropertycare.com (DNS at Squarespace). tjsmanagement.com forwards to it.

## Structure
- index.html, pages/{about,hardscaping,mulching,our-work,reviews,testimonials,contact}.html
- css/style.css (global), js/components.js (shared nav panel + footer), js/main.js
- images/{founders,logos}, images/hardscaping/{before,after,other}, images/mulching/{before,after,other}
- afterN.JPG pairs with beforeN.JPG. Paths are case-sensitive (.JPG).

## Conventions
- The slide-out nav and footer are injected by js/components.js. Never hardcode a nav panel in a page (it caused a double-open bug).
- Every page has its own full-photo hero: 78vh, grid `1fr auto 1fr` (estimate pill, centered logo, hamburger). Homepage hero is 100vh. `.site-top-bar` is hidden on hero pages.
- No emojis in UI sections. Professional look. CTA sections are white with a dark green button, not green boxes. No sticky call button.
- Services: only Hardscaping and Mulching & Bed Work (Trimming & Edging was removed).
- Homepage "What We Do" cards: Patios & Paver Work, Mulching & Bed Work, Fire Pits & Outdoor Living. Patios and Fire Pits both link to hardscaping.html.
- Our Work tabs: All Projects, Patio & Paver Work, Mulching & Bed Work, Fire Pits & Outdoor Living. All items are before/after pairs.

## Contact info
- Phones: 585-364-1594
- Email: tjspropertycarellc@gmail.com
- Reviews page links to Google review (https://maps.app.goo.gl/WEJ5yDwt8vh7hZ4Q9); pages/testimonials.html holds the customer review cards.
- GA4 tag: G-G55DL7P15L (in every page's head)

## In progress
- Renaming "Property Management" to "Property Care LLC" across the site. The logo image still says Property Management.

## Working style
- Change only what I ask. Don't touch image paths or unrelated code.
- Keep replies short.