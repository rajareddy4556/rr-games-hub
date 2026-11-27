# RR Games Hub 1.0

Mobile-first static browser games site. Includes responsive homepage, search and category filters, a playable Neon Dash endless runner, local best-score saving, and starter About/Privacy/Contact pages.

## Deploy using Cloudflare Pages
1. Upload these project files to a GitHub repository.
2. In Cloudflare Dashboard choose Workers & Pages → Create → Pages → Connect to Git.
3. Select your repository. Framework preset: None. Build command: leave blank. Build output directory: `/` (repository root).
4. Deploy. Test the provided `pages.dev` address on mobile and desktop.

## Before public launch
- Replace Contact page with an email address you control.
- Review the privacy policy for your real hosting and any analytics/advertising you add.
- Test on multiple browsers and screen sizes.
- Add original games and useful descriptions. The cards marked Coming Soon are not playable yet.
- Do not add advertising until approved by the ad network. Never click your own ads or encourage invalid clicks.

No build step or paid dependencies required. Google Fonts is loaded remotely; system fonts are used as fallbacks.
