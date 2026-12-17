# Kids See the States

A privacy-conscious, photo-led family travel publication. This is a separate static website; it does not use or modify AL Recruiting code or infrastructure.

## What's included
- Responsive home page, clickable 50-state tile map and searchable state directory
- Oahu hub and three experience-based guide drafts (Ko Olina / Aulani beach, Pearl Harbor, Turtle Bay)
- Road Trips, Family Travel Tips, About, Privacy & Disclosures pages
- Zero dependencies or paid CMS services; plain HTML/CSS/JS; no cookies, trackers, or ads installed
- Designed photo placeholders that can be replaced with original images

## Add travel photos
1. Export selected landscape/attraction images to WebP or compressed JPEG, ideally 1600–2000 px wide and < 400 KB each.
2. Put them in `photos/` with the filenames listed in `photos/README.md`.
3. The placeholder scenes automatically become your images when the paths exist.
4. Do not add recognizable faces of children, location metadata, or private information. Strip EXIF/GPS metadata before uploading.

## Preview locally
From this directory run `python3 -m http.server 8000` and browse http://localhost:8000.

## Publish free for commercial use (subject to provider terms)
Option A (Cloudflare Pages): Create a GitHub repository, upload these files, then use Cloudflare Pages > Create project > Connect to Git > select repo. Production branch `main`, build command blank, output directory `/` (or use `.` if required). Connect domain kidsseethestates.com only when ready. Cloudflare account/domain setup must be completed by the owner.
Option B: Cloudflare Pages direct upload: upload the website directory or ZIP via Pages dashboard if available on your account. Git integration is recommended for repeat updates.

## Content and publishing standards
Oahu articles only state firsthand experiences confirmed by the site owner: visiting the public-facing beach in front of Aulani without staying at the hotel, visiting Pearl Harbor, and snorkeling at Turtle Bay. Other logistical details are framed as questions to check with official operators, not fixed claims. Replace editorial draft notes with confirmed details before marketing articles as comprehensive guides. Do not misrepresent public beach access as access to resort-only amenities.

The brand starts with US trips; international content can be added later. Before adding affiliates/ads, review privacy rules, disclosures, and host terms. This starter site isn't integrated with an admin dashboard yet; articles are editable HTML files.