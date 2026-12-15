# 8HOURS — Creator Brief

Open `index.html` in a browser to preview. Everything creators read comes from `content.js`;
`index.html` only renders it. Sections with no content hide themselves.

## Sharing
Upload this whole folder to any static host (Netlify drag-and-drop, Vercel, Cloudflare Pages,
GitHub Pages). Keep the files together — `content.js` and the media sit next to `index.html`.
The page is set to noindex (robots.txt, _headers, meta tag), but anyone with the link can open it.



## Updating
Do not edit `content.js` by hand if you have the source `brief.json` — change `brief.json` and run
`build_brief.py` again: it re-validates and changes the cache version, so creators see the new copy.
