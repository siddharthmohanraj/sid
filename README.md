# SIDNIX static website preview

## Files

- `sidnix-preview-v14.html` — homepage and interactive frontend preview.
- `privacy-policy.html`, `terms.html`, `404.html` — public policy and error pages.
- `robots.txt`, `sitemap.xml` — crawler guidance for `https://sidnix.online`.
- `favicon.svg`, `app-icon.png`, `site.webmanifest`, `share-card.png` — brand icons, app metadata, and social preview artwork.

## Local preview

Open `sidnix-preview-v14.html` in a browser. For local testing of the policy pages and their relative links, serve this folder from a local static web server.

## Deployment

Deploy these files at the domain root over HTTPS. Configure the host to serve `sidnix-preview-v14.html` as `/` (or rename it to `index.html` during deployment), and configure `404.html` as the host's not-found page. Keep all listed assets and HTML pages at the same root paths. After publishing, verify that `https://sidnix.online/robots.txt`, `/sitemap.xml`, `/privacy-policy.html`, `/terms.html`, `/404.html`, `/favicon.svg`, `/app-icon.png`, and `/share-card.png` resolve.

The policy pages are starter drafts and should be reviewed for the final hosting, legal jurisdiction, and production data practices before launch.

## Analytics and enquiries

The page does not load Google Analytics until a visitor accepts optional analytics. Before launch, add the SIDNIX GA4 measurement ID to `GA4_MEASUREMENT_ID` in the inline script in `sidnix-preview-v14.html`. Analytics remains inactive while that value is blank.

The enquiry form only validates in the browser and does not transmit or persist submissions. Connect it to a secure backend endpoint before advertising it as a working contact form. The admin panel is also a local preview, not a production dashboard.

## Quality checks

The static site has no package installation or build step. Test the home page and policy links at phone, tablet, and desktop widths; submit the form empty and with valid values; verify that analytics stays unloaded when consent is rejected; and check the deployed metadata, sitemap, robots file, favicon, share image, and host-level 404 response.
