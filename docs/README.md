# BurnRoll public website

Production runs on Cloudflare Pages via Direct Upload, project `burnrollapp`.

- https://burnrollapp.pages.dev/
- https://burnrollapp.pages.dev/support/
- https://burnrollapp.pages.dev/privacy/

The existing GitHub Pages site at https://vitaliibadion.github.io/burnroll/ remains available for installed versions. Both copies declare the Cloudflare URLs as canonical. Keep links to local assets relative so both hosts work.

## Publishing updates

From the repository root, package only public assets.

```sh
mkdir -p .build/pages
(cd docs && zip -q -r ../.build/pages/burnrollapp.zip index.html home.css styles.css icon.png share.jpg swipe.webp robots.txt sitemap.xml support/index.html privacy/index.html tips/*.mp4 tips/*.jpg)
```

Upload the ZIP as a production deployment in the Cloudflare Pages project. Verify the homepage, support, privacy, videos and sitemap over HTTPS. Pushing docs to main updates the GitHub Pages fallback only.
