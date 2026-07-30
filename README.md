# Evergreen Hearts 🎬❤️

A fake, modern demo website for a Hallmark-style movie channel called **Evergreen Hearts**.
The channel features one original romance movie per season — Spring, Summer, Fall, and
Winter. Clicking a movie's poster on the homepage opens a dedicated page with the full plot
synopsis and cast list.

This is a static site built with plain HTML, CSS, and vanilla JavaScript — no build step or
dependencies required.

## Structure

```
.
├── index.html            # Homepage with the 4-movie grid
├── movies/
│   ├── spring.html        # Love Blooms in Cherry Creek
│   ├── summer.html        # Sparks at Lighthouse Bay
│   ├── fall.html           # Pumpkin Spice & Second Chances
│   └── winter.html         # Mistletoe at Maple Lodge
├── css/
│   └── style.css          # Shared styling (design system + pages)
├── js/
│   └── main.js             # Mobile nav, scroll reveal, active nav link
└── images/
    ├── spring.jpg
    ├── summer.jpg
    ├── fall.jpg
    └── winter.jpg
```

## Running locally

No build tools are needed. From the project root, start any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Notes

- All movies, actors, and the "Evergreen Hearts" channel are entirely fictional and made up
  for demonstration purposes only.
- Poster artwork is AI-generated illustration, not real movie stills.
