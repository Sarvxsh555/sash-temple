# Sash

An interactive five-chapter night walk through a Kyoto mountain temple, rendered live in Three.js and layered with cinematic generated imagery. Powered by **OneSash**.

[**View the source**](https://github.com/Sarvxsh555/sash-temple) · [**Read the build prompt**](PROMPT.md)

## What it does

- Moves a live WebGL camera through a mountain temple as the page scrolls.
- Combines procedural architecture, lantern light, fog, rain, drifting leaves, a vermilion moon, and a restrained bloom pipeline.
- Layers editorial typography, a live 3D **SASH** wordmark rendered in `Onest`, generated scene plates, and alpha-preserving WebP foreground elements over the 3D world, with section-specific fade and blur transitions.
- Includes chapter navigation, a responsive mobile layout, reduced-motion behavior, and a custom cursor for precise pointer devices.
- Features **OneSash** footer attribution styled to match the site's obsidian, sage-bone, and vermilion palette.

## How it is made

Sash is a deliberately small static site. [index.html](index.html) contains the document structure, CSS, procedural scene construction, scroll choreography, and interaction logic. A vendored Three.js r149 build provides WebGL rendering without a package manager or build step.

The temple, torii, lanterns, moon, terrain, rain, leaves, fog, and post-processing are constructed at runtime. Optimized WebP scene plates, foreground cutouts, and the palette-matched **OneSash** emblem sit in standard HTML layers, giving the page collage-like depth while keeping the camera path and lighting live.

## Run locally

From the repository root, run:

```bash
python -m http.server 4173 --bind 127.0.0.1
```

Then visit [http://127.0.0.1:4173/](http://127.0.0.1:4173/).

There is no build step, environment variable, analytics script, or runtime network dependency. Python is used only to serve the static files locally; any equivalent static server will work.

## Deploy to Vercel

[vercel.json](vercel.json) is configured for zero-build static deployment on Vercel (`cleanUrls: true` and cache headers for `/secret-pathways-assets/`):

- **Vercel Dashboard**: Import `Sarvxsh555/sash-temple`, leave **Framework Preset** set to `Other`, leave the build command empty, and keep `.` as the output directory.
- **Vercel CLI**:

```bash
npx vercel login
npx vercel --prod
```

## Project structure

```text
sash-temple/
├── index.html
├── vercel.json
├── PROMPT.md
├── README.md
├── assets/
│   └── kage-preview.webp
└── secret-pathways-assets/
    ├── fonts.css
    ├── onesash-logo.webp
    ├── three.min.js
    ├── generated/
    └── foreground/png/
```

## Attribution & License

Sash is customized and branded for **OneSash** based on the original open design study [Kage](https://github.com/MengTo/kage) inspired by Japanese temple architecture and night gardens. It is not affiliated with a specific temple, cultural institution, or tourism organization.

The vendored Three.js r149 runtime remains covered by its included MIT license notice. All original upstream Kage design study rights remain with their respective author.
