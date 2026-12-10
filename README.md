# Siwan Kim

Personal website of Siwan Kim, PhD student in the School of Data Science at the University of Virginia.

**Live site:** https://kim-siwan.github.io

## Structure

The site is a single static page with no build step. GitHub Pages serves `index.html` as is; `.nojekyll` turns off Jekyll processing.

```
index.html     The whole site: markup, styles and scripts
images/        Profile photo and journey covers (journey-01.jpg … journey-06.jpg)
files/         CV (PDF)
```

## Updating

All edits happen in `index.html`.

- **Updates:** add an `<li>` to the top of the Updates list. The newest three show by default (set by `data-show` on the section); the rest fold behind "Show all".
- **Journey:** edit the `TRACKS` list near the bottom of the file (year, title, image, alt text, description). Covers are square images in `images/`.
- **CV:** upload the new PDF to `files/` and update the CV link in the top bar.

To preview locally, open `index.html` in a browser.
