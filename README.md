# ROYAL GAMING

A responsive browser-based gaming arcade starter.

## Run
Open `index.html` in a modern browser. No build step is required.

## Included
- Responsive dark/neon gaming landing page
- Demo player sign-in stored in this browser
- Tic Tac Toe vs a simple computer opponent
- Memory Match
- Reaction Rush
- Local points and demo leaderboard

## Important
This is a front-end demo. Login/PIN, points, and leaderboard are stored in localStorage on the current device and are not secure accounts or a shared online leaderboard. Do not use real passwords or payment information. For a public launch, connect a secure backend, database, authentication provider, rate limiting, and server-side score validation.


App icon: `royal-gaming-icon.png` (512×512).

## Android phone / PWA setup
This project now includes a web app manifest and service worker. It must be hosted on HTTPS (or localhost) for installability and service-worker support. Open the hosted URL in Chrome on Android, then use Chrome menu > Install app / Add to Home screen.
This creates an installable web app, not a Play Store AAB. For Play Store publishing, package the hosted PWA with a trusted Android wrapper/build service and complete Play Console testing/review.
