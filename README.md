# ASTR/PTYS 206 Class Portfolio

**Author:** Raymundo "R@y" Olguin
**Course:** ASTR/PTYS 206, Exploration of the Solar System, University of Arizona, Fall 2026
**Instructor:** Dr. Joe Schools

An interactive web portfolio of five research essays and one original mission concept, RAY 3D (Radiometry and Altimetry of Europa's Icy Surface in 3D). It is a static site written in plain HTML, CSS and JavaScript with no frameworks and no build step, so GitHub Pages can serve it as is.

## What the site contains

| Section | Content |
|---|---|
| Index | Title, animated orbit map linking to each piece, a synthetic digital terrain model strip, and a dashboard computed from the page |
| Essay 01 | Measuring Mars from Orbit (Mars Reconnaissance Orbiter, HiRISE stereo and DTMs) |
| Essay 02 | The Faint Young Sun Paradox |
| Essay 03 | Robotic vs. Human Exploration |
| Essay 04 | The Greenhouse Effect on Earth and Venus |
| Essay 05 | Water or Lava? (three Martian water claims tested) |
| Mission | RAY 3D Europa flyby and lander concept, with the recorded 6.5-minute mission pitch video and the original proposal poster, final paper and outline viewable page by page and downloadable as PDF |
| Conclusion | What I learned, one lesson per piece |
| Vocabulary | 44 searchable technical terms linked to the pieces that use them |

Every piece has a storyline animation, interactive diagrams, a rotating procedural planet, LaTeX-typeset equations (KaTeX), references and an AI comparison section.

## File structure

```
ASTR-PTYS-206-Portfolio/
├── index.html        The whole site: markup, styles and scripts in one file
├── .nojekyll         Tells GitHub Pages to serve files as they are
├── README.md         This file
├── img/              Essay figures, RAY 3D logo, favicons, social preview image
├── docs/             Mission documents: three PDFs and their page images (pg-*.jpg)
├── media/            RAY 3D mission pitch video (MP4, H.264, 20 MB) and its poster frame
└── katex/            KaTeX 0.16 math renderer (katex.min.js, katex.min.css, fonts/)
```

Navigation uses the URL hash, for example `index.html#essay-3`, `#mission` or `#vocabulary`, so each section can be linked directly.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `ASTR-PTYS-206-Portfolio`.
2. Upload the **contents** of this folder (not the folder itself) to the repository root: on the repository page choose **Add file > Upload files**, drag everything in, including the hidden `.nojekyll` file, and commit.
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/ASTR-PTYS-206-Portfolio/`.

To preview locally, open `index.html` in a browser. The site makes no external network requests, so it also works offline.

### Social preview image

Link previews on LinkedIn, X and Facebook require an absolute image URL. After publishing, edit the `og:image` line in `index.html` to the full address, for example:

```html
<meta property="og:image" content="https://<your-username>.github.io/ASTR-PTYS-206-Portfolio/img/social-preview.jpg">
```

## Updating content

- **Text:** edit `index.html` directly. Each essay is an `<article class="piece" data-route="essay-N">` block.
- **Pitch video:** replace `media/RAY3D_Mission_Pitch.mp4`. Keep it under 25 MB so it can be uploaded through the GitHub website (larger files need git, up to 100 MB). Encode as MP4 with H.264 video and AAC audio so every browser can play it.
- **Mission documents:** replace the PDF in `docs/` and its page images `docs/pg-<name>-<page>.jpg` (rendered at 150 dpi). If the page count changes, update `n:` for that document in the `W.docs` function inside `index.html`.

## Credits

- Essays, HiRISE DTM figures, RAY 3D mission concept and RAY 3D logo: Raymundo "R@y" Olguin.
- Spacecraft and planetary images: NASA/JPL-Caltech, DLR and others, credited in each figure caption.
- Math rendering: KaTeX (MIT License).
- Mars clock: Allison, M., & McEwen, M. (2000), Planetary and Space Science, 48, 215 to 235.

Student coursework. Not affiliated with or endorsed by NASA.
