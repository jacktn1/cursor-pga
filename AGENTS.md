# PGA Yorkshire Website

## Overview
Cinematic, scroll-driven homepage for PGA Yorkshire.
The entire page narrates a golf shot from tee to hole.
User scroll controls every animation frame.

## Tech Stack
- Vanilla HTML/CSS/JS - single index.html file
- GSAP 3.13 + ScrollTrigger + SplitText + CustomEase
- Lenis 1.2.3 smooth scroll
- All libraries from CDN, no build tools needed
- Open index.html directly in browser

## Critical Animation Rules
- scrub: 1 always (never scrub: true)
- All animations in gsap.matchMedia() for reduced-motion
- GPU only: transform + opacity, never top/left/width/height
- Lenis drives ScrollTrigger via gsap.ticker
- CustomEase 'soft': '0.7, 0, 0.3, 1'

## Section Map
1. Hero / Tee Box - pin 350vh - The swing
2. Ball in flight right - pin 280vh - Local Events
3. Ball in flight left - pin 250vh - Local News
4. The Bounces - pin 400vh - Competition Results
5. The Putt - pin 320vh - Social Media
6. Hole Edge - pin 220vh - Player Profiles
7. Ball Drops - no pin 200vh - Cross-section + Hole in One
8. Footer - static

## External Data (Bluegolf)
Tournament schedule: https://pgagbi.bluegolf.com/bluegolf/pgagbi26/schedule/yorkshire/index.htm?display=champ
Order of merit: https://pgagbi.bluegolf.com/bluegolf/pgagbi26/chapter/north/poy/yorkshire/index.htm?start=0&sort=standings
Player profile example: https://pgagbi.bluegolf.com/bluegolf/pgagbi25/profile/gdavies16/bio.htm
Note: Bluegolf blocks scraping + iframe. Use static
placeholder tables. Client will arrange API access.

## Placeholder Data
All text, names, scores, venues are placeholders.
Real content will be supplied by client.

## Known Future Work
- Real photography to replace CSS/SVG golfer scene
- Bluegolf API integration for live data
- /events.html, /news.html, /players.html, /results.html pages
- Email list backend (MailChimp or similar)
- Social media URLs confirmed by client
