# Metropol Kavtaradze — scroll ride

A self-contained landing page: `index.html` holds all code, styles, fonts and the logo; `media/` holds the scene pictures (`s*.webp`) and flight videos (`c*.mp4`). Files ending in `m` are the lighter phone versions. On portrait phones the flights are not scrubbed with the finger: each scene is a sharp picture (`s*p.jpg`), and moving to the next scene plays the flight between them as a normal video (`p*.mp4` forward, `p*r.mp4` reversed for scrolling up), which iPhones play smoothly. Add `?seq=1` to the address to try the phone version on a computer.

## Host on GitHub Pages
1. Create a repository and upload the contents of this folder (index.html, media/, .nojekyll).
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open the address GitHub shows (https://<user>.github.io/<repo>/).

It works on any static host (Netlify, Vercel, Cloudflare Pages). Open it through a web address, not by double-clicking the file.
