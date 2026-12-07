# Self-Balancing Furuta Pendulum

Project website for ECE/ES 155 — Systems and Control, Harvard SEAS.

A rotary inverted pendulum that holds a dry-erase marker upright by spinning the
arm beneath it, under a discrete-time LQR running at 200 Hz on a Teensy 4.0.

**Diego Cuevas Vega** — physical design, fabrication, hardware integration
**Susanna Barouch** — embedded software, controller design, log analysis

## Contents

```
index.html      the whole site — one file, all CSS and JS inline
img/            photographs used on the page
```

No build step and no dependencies. Open `index.html` in a browser, or serve the
folder. The only external request is the Google Fonts stylesheet.

## Publishing with GitHub Pages

Push this folder to the repository root, then in **Settings → Pages** set the
source to the `main` branch, folder `/ (root)`. The site appears at
`https://<user>.github.io/<repo>/`.

## Still to fill in

Three links point at the placeholder anchor `#report` — the one in the top bar,
the hero button, and the footer button. Replace `href="#report"` with the URL of
the final report PDF in all three places.

The hero also carries a placeholder panel reading *Final demonstration video —
to be added*; replace that `div.play` with an `<iframe>` or `<video>` once the
demo video is uploaded.
