# Ripple

A 3.6-second water intro for static websites. Tap or drag to create ripples, then follow the expanding wave to the destination page.

[راهنمای فارسی](README.fa.md) · [Landscape clip](water.mp4) · [Portrait clip](portrait.mp4)

![A water drop forming a crown above a blue pool](preview.jpg)

## Publish on GitHub Pages

1. Place the extracted files directly in the repository root, keeping the lowercase filenames.
2. In Settings → Pages, select **Deploy from a branch**, your publishing branch and **/ (root)**. Save.
3. Open the published site. The entry page plays one clip, then opens the adjacent `test.html`. Use the replay button to start again.

All paths are relative. No package installation, build step, Python or database is required.

## Customize

Replace the sample content of `test.html` with your own page. Keep its filename and location. The player, styles and interaction code are embedded in the HTML files. Only the five files below are needed for hosting.

| File | Purpose |
| --- | --- |
| index.html | Entry, playback and navigation |
| test.html | Sample destination with a replay button |
| water.mp4 | Landscape, 1920 × 1080 |
| portrait.mp4 | Portrait, 720 × 1280 |
| lite.mp4 | Data-saving version, 1024 × 576 |

The clips are pre-rendered at 60 fps. WebGL 2 adds live touch ripples on supported browsers. The entry respects reduced motion and allows Escape to skip. If autoplay is blocked, a short CSS ripple plays instead.

## Troubleshooting

If the site opens a 404, check that `index.html` is at the top level of the published directory. If the error occurs after playback, check that `test.html` is in the same directory and that its case matches.
