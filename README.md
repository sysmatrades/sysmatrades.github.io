# sysmatrades.github.io

Portfolio site for **SysmaTrades** — systematic trading systems built end to end.

Static HTML, CSS and JavaScript with no build step. Hosted for free with GitHub Pages at <https://sysmatrades.github.io>.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Structure

```text
.
├── index.html          # page content
├── 404.html            # fallback for unknown routes
├── styles.css          # layout, theme and responsive styles
├── script.js           # nav, scroll reveal, copy button
├── assets/
│   ├── avatar.jpg      # nav logo and social image
│   ├── favicon.png     # browser and home-screen icon
│   ├── og-image.jpg    # 1200×630 social share card
│   └── certificates/
│       └── pip-collector.png   # redacted: name replaced, QR removed
└── .nojekyll           # serve files directly, no Jekyll processing
```

The logo and social image use `assets/avatar.jpg`; the favicon is a 180×180 `assets/favicon.png`; the Open Graph/Twitter share image is `assets/og-image.jpg` (1200×630). All three are rendered from the SysmaTrades brand mark. Replace them together when the brand mark changes.

## Adding certificates

1. Add the image under `assets/certificates/`.
2. Duplicate the `<figure class="cert-card">` block in `index.html` and update the image `src`, `alt` and caption.

## Design tokens

- Background: `#020806` (near-black green with a bottom emerald glow and subtle grain)
- Accent: `#15c8a0` · Accent light: `#4de3bd` · Deep: `#0b8f75`
- Display type: Archivo (bold/extra-bold) · Body: Inter · Code/labels: IBM Plex Mono
- Wordmark style: white, uppercase, heavy geometric sans with tight tracking
