# Developer Companies

Scroll-driven 3D landing pages for real estate developers. Each company has its own folder; the root `index.html` is a hub that links to all of them.

```
developer-companies/
├── index.html          ← hub page listing every company
├── .nojekyll
└── metropol/           ← Metropol — Kavtaradze (Tbilisi)
    ├── index.html
    └── media/          ← scene pictures (s*.webp) and flight videos (c*.mp4)
```

## Live

- Hub: https://hitmaan444.github.io/developer-companies/
- Metropol: https://hitmaan444.github.io/developer-companies/metropol/

## Adding a new company

1. Copy the `metropol/` folder and rename it, e.g. `newcompany/`.
2. Replace the pictures and videos in `media/` (same file names) and the text in its `index.html`.
3. Add a card for it in the root `index.html`.
