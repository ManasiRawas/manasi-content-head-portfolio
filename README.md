# Manasi Rawas — portfolio

A static site: one `index.html` plus `assets/`. No build step or dependencies.

## Run locally
```
cd manasi-portfolio
python3 -m http.server 8000
```
Open http://localhost:8000. (Opening index.html directly also works, but some browsers block video seeking from file://.)

## Deploy to Vercel
1. Push this folder to a new GitHub repo, e.g. ManasiRawas/manasi-portfolio.
2. In Vercel: Add New → Project → import the repo. Framework preset: Other. No build command, output directory `.`.
3. Deploy. Optionally add a custom domain under Settings → Domains.

GitHub Pages also works: Settings → Pages → deploy from branch `main`, folder `/`.

## Adding missing assets
- Video 03 (speaking clip): put the MP4 in `assets/`, then in `index.html` replace the `<div class="ph">…</div>` inside the third `.v-item` with
  `<figure class="vp" data-src="assets/reel-03.mp4" data-poster="assets/reel-03-poster.jpg" data-label="Video 03, The voice"></figure>`
- Sazeri photos and reels: add files to `assets/`, then edit the `G` array in the script (gallery) and the `.slots` block in chapter 04.
- Shrink phone videos before adding them:
  `ffmpeg -i in.MOV -c:v libx264 -preset veryfast -crf 26 -vf scale=720:-2 -c:a aac -movflags +faststart out.mp4`

## Editing text
Podcast concepts (`C`), research plan (`STEPS`, `AREAS`), timeline (`J`), workflow (`P`) and languages (`L`) are plain arrays near the bottom of `index.html`.
