# Nth Silicon website

The landing page for Nth Silicon: chip design that gets better every time it runs.

It's a single static page with no build step.

- `index.html`: the whole page (markup, styles and a small script for the hero animation).
- `assets/placement/`: 24 Blender renders of a toy floorplan being optimised, one per snapshot of the run. The page plays through them and shows the real wire length at each step.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy

Any static host works. For GitHub Pages: Settings → Pages → deploy from the `main` branch, root folder.

## Before going live

Contact email is set to krish@nthsilicon.com in the contact section of `index.html`.
