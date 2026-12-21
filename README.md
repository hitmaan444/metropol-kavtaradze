# Metropol Kavtaradze — scroll ride

A self-contained landing page: `index.html` holds all code, styles, fonts and the logo; `media/` holds the scene pictures (`s*.webp`) and flight videos (`c*.mp4`). Files ending in `m` are the lighter phone versions. `media/f/` holds the flights as sharpened JPEG picture frames (the centre 3:4 of each clip, every second frame, 810×1080), which portrait phones draw on a canvas instead of scrubbing the video. Phones show the scenes from the `s*p.jpg` copies. Add `?seq=1` to the address to try the phone flight player on a computer.

## Host on GitHub Pages
1. Create a repository and upload the contents of this folder (index.html, media/, .nojekyll).
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open the address GitHub shows (https://<user>.github.io/<repo>/).

It works on any static host (Netlify, Vercel, Cloudflare Pages). Open it through a web address, not by double-clicking the file.
