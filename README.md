# nightshiftmusic.org

The website for [Nightshift](https://github.com/Jannehy/nightshift), served by
GitHub Pages. Plain HTML and CSS — no build step, no dependencies.

```
index.html              the page
style.css               the styling
CNAME                   the custom domain
assets/mark.svg         the logo, drawn with currentColor so CSS can tint it
assets/favicon.svg      the same mark with the colour baked in
assets/icon.png         1024 px app icon, used as the touch icon and preview image
assets/screenshots/     the app screenshots shown in the "Apps" section
```

`assets/mark.svg` is generated, not drawn by hand:

```bash
# from the nightshift-ios repository
Tools/make-icon.py --svg ../nightshift-web/assets/mark.svg
```

The same script rasterises the app icons for iOS and Android and prints the
geometry as source constants, so the logo is identical everywhere.

## Publishing

Settings → Pages → Source: *Deploy from a branch*, `main` / `root`. GitHub reads
`CNAME` and issues the certificate itself once the DNS records point at it.
