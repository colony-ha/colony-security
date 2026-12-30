# COLONY SECURITY

Privacy-first browser security utilities by COLONY.

## Hosting
Static website for GitHub Pages. Built with HTML, CSS and JavaScript. No backend, database, Cloudflare service, account system or custom server is required.

## Included tools
- Password strength estimate (local browser only)
- URL structure analyzer (heuristics only; not a live reputation check)
- QR image reader using the browser BarcodeDetector API (browser support varies)
- SHA-256 / SHA-1 file hash calculator (local browser only)
- Cryptographically secure password generator using Web Crypto
- Static security awareness lessons

## Publish with GitHub Pages
1. Open repository Settings.
2. Select Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select branch main and folder /(root), then Save.
5. Open the Pages URL shown in Settings after deployment completes.

## Privacy and limitations
No user accounts, database, backend or custom server. Passwords and files are processed locally by the browser and are not uploaded by these tools. The URL analyzer checks URL structure only; it does not query threat-intelligence services or verify a site's reputation. QR scanning depends on browser support for BarcodeDetector. Security results are educational indicators, not guarantees that a file, link or device is safe.

## Files
- index.html — app structure
- style.css — responsive dark UI
- app.js — translations and browser-only tools
