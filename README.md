# VISCOTIPS
Responsive football predictions website starter.

## Pages
- index.html — homepage and featured picks
- predictions.html — free predictions
- vip.html — VIP picks with Telegram post links
- results.html — settled results and seven-date switcher
- admin/index.html — browser JSON editor

## Public data
- data/predictions.json — predictions
- data/teams.json — team names and logo paths
- data/settings.json — public settings

The records currently included are sample placeholders. Replace them with real fixtures and picks before publishing. Use status values pending, won, lost or void; prediction type values free or vip. Each VIP record can include a telegramUrl.

## Admin and security
The admin page currently validates and downloads JSON; it does not save directly to GitHub and it has no login. Direct GitHub saving requires a protected server-side service with a narrowly scoped GitHub credential stored as a server secret. Never place a GitHub token or admin password in browser JavaScript or this public repository.

Subscriber information, payment details and credentials must be stored in a private database/protected backend, never in this public repository. No subscriber database, payment integration or Telegram membership verification is included yet.

## Hosting
Serve this folder through a static web server (for local testing: python -m http.server 8000). The public pages can be deployed on GitHub Pages. The second domain is not yet connected; both domains can be pointed to one shared public data endpoint in a later deployment step.
