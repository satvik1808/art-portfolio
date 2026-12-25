# Art portfolio

Drawings, digital paintings, ink and Blender renders by Satvik Singh.

**See it live: [satvik1808.github.io/art-portfolio](https://satvik1808.github.io/art-portfolio/)**

[![Digital painting looking up at an apartment block on a summer day](media/sky-street.jpg)](https://satvik1808.github.io/art-portfolio/)

## How it works

One static page, with no build step or framework. `index.html` holds the layout, the styles and the list of works; the images and videos are in `media/`. Blender loops play as you scroll past them, and any piece opens larger when you click it.

To view it locally, open `index.html` in a browser.

## Add a piece

1. Put the image in `media/` as `<id>.jpg`.
2. Add an entry with the same `id` to the `art` list in `index.html`: title, medium, kind (`drawing`, `painting`, `ink` or `3d`), width, height and a description for screen readers.

For a video, add `<id>.mp4` and `<id>-poster.jpg`, then an entry in the `reels` list.

## Rights

All artwork is by Satvik Singh. All rights reserved.
