# TerraForRhino — website

Static site. No build step, no dependencies, no framework. One HTML file plus a `media/` folder.

```
/
├── index.html      ← the home page: videos + Download button
├── README.md
└── media/          ← your images and videos
    ├── hero.webp
    ├── paths.mp4
    ├── paths.webp
    └── ...
```

## Publish

1. Push this repo to GitHub (public).
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
3. Wait ~1 minute. Site is live at `https://<user>.github.io/<repo>/`.

Every `git push` to `main` republishes. That is the entire deployment pipeline.

## Home page

The home page has the slides, features, tutorials, pricing, and the Rhino version and install cards.

- Install card: put the recording in `media/install.mp4` and set `INSTALL_CLIP` in `index.html`.
- Rhino card: `media/rhino-logo.png` is McNeel's own file from rhino3d.com/reseller/graphics. Don't recolour or crop it.
- Launch day: set `SHOW_TUTORIALS` to true and `RELEASE_NOTE` to "".

## Checkout page

`pay.html` opens Paddle's checkout for priority wind runs. It is Paddle's default payment link, and the wind server sends buyers to it, so don't rename it. The token in it is Paddle's public client-side token. Never put an API key or a webhook secret in this repo.

## Media rules (this is where the money and the load time go)

**Never ship a GIF.** A 10-second screen recording is ~25 MB as a GIF and ~1.5 MB as an MP4, and it looks better. Convert everything:

```bash
# GIF → MP4
ffmpeg -i in.gif -movflags faststart -pix_fmt yuv420p \
  -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" out.mp4

# screen recording → web MP4 (1280 wide, no audio)
ffmpeg -i in.mp4 -an -vf "scale=1280:-2,fps=24" \
  -c:v libx264 -crf 26 -preset slow -movflags faststart out.mp4

# poster frame (shown before the video loads)
ffmpeg -i out.mp4 -vframes 1 -q:v 4 out.jpg

# stills → WebP, max 1600px
ffmpeg -i in.png -vf "scale='min(1600,iw)':-1" -q:v 78 out.webp
```

Targets: MP4 under 3 MB, WebP under 300 KB.

Optimise **before** the first commit. Git keeps every version of every binary forever — a 40 MB GIF committed once and deleted later still lives in the repo history.

## Custom domain (optional)

1. Buy the domain (Cloudflare Registrar or Porkbun, roughly £9–12/year at cost).
2. DNS: four `A` records for the apex → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Plus a `CNAME` for `www` → `<user>.github.io`.
3. GitHub → Settings → Pages → Custom domain → enter it → tick **Enforce HTTPS**.

## Cost

Hosting: £0. GitHub Pages is free for public repos, with soft limits of 1 GB site size and 100 GB bandwidth per month — far beyond what this needs if the media rules above are followed.

## Feature pictures

Clicking a card under "What Terra can do" shows a picture and one line for each topic, from `FEATURE_TOPICS` in `index.html`.

To replace a placeholder, put a 960 x 600 WebP in `media/features/` and fill in that topic's `image` and `alt`:

```bash
ffmpeg -i in.png -vf "scale=960:600:force_original_aspect_ratio=increase,crop=960:600" -q:v 82 media/features/sunlight.webp
```

## Videos

`index.html` lists every tutorial video: search, five categories, one big player.

To publish a video:

1. Export the MP4 (1440p, H.264) and put it in `media/videos/`, for example `media/videos/sunlight.mp4`.
2. Optional: a still with the same name as `.webp` (`media/videos/sunlight.webp`) is used as the poster.
3. In `index.html`, find the `VIDEOS` list near the bottom and set that video's `file:"sunlight.mp4"`.
4. Push. A video with `file:""` shows "Coming soon".

Each video has its own link, `#sunlight` on the home page (the title in lower case with dashes). Old `videos.html` links forward to the home page.
