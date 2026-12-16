# The Killer Taco: demo site

403 W 7th St, Georgetown TX 78626 · (512) 591-3113 · 4.8 Google (598)

No-build static site (HTML/CSS/JS). Open `index.html` through any static server to preview.

## Pain points it fixes
- Only a Facebook page, no hours posted anywhere they own
- Menu lives only on social; prices unknown until the window
- 598 strong reviews aren't on anything they own
- Catering requests have nowhere to go

## Look
Anybody (wide) + Archivo + JetBrains Mono. Asphalt, bone, salsa red, yolk. Poster-style truck menu with tabs, live open/closed pill, catering form.

## Owner edits
- Hours: `data/hours.json` (live open/closed pill and today's row work it out in Central Time).

## To confirm with the owner (tagged on the page)
- Hours (Wed to Sun 11 to 8 from a Wilco Sun story; another listing shows 9 AM)
- Every price (reviews say about $10 a taco, $8 fries)
- Breakfast days/times
- Whether catering is offered
- The free beer perk reviewers mention

## Built in
- Strict CSP (no inline JS/CSS, no third-party hosts), security headers in `_headers` and `vercel.json`, self-hosted OFL fonts.
- WCAG AA: semantic landmarks, skip link, keyboard tabs and menu, labelled forms with inline errors, axe-core: 0 violations. All motion off under `prefers-reduced-motion`.
- Forms are demo only (client-side checks + honeypot, nothing sent). Wire to a real endpoint and validate server-side before launch.
- Photos: none yet. Real photos from the business's Google/Facebook listing get added next.
