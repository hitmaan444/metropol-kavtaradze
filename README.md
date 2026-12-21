# Metropol Kavtaradze — scroll ride

A self-contained landing page: `index.html` holds all code, styles, fonts and the logo; `media/` holds the scene pictures (`s*.webp`) and flight videos (`c*.mp4`). Files ending in `m` are the lighter phone versions. `media/f/` holds the flights as picture frames (the centre 3:4 of each clip), which portrait phones draw on a canvas instead of scrubbing the video, so scrolling stays smooth on iPhone.

## Host on GitHub Pages
1. Create a repository and upload the contents of this folder (index.html, media/, .nojekyll).
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open the address GitHub shows (https://<user>.github.io/<repo>/).

It works on any static host (Netlify, Vercel, Cloudflare Pages). Open it through a web address, not by double-clicking the file.
