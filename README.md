# Image Gallery

A lightweight, responsive image gallery page — fast loading, keyboard friendly and dependency-free.

## Features

- **Responsive grid** — Images reflow cleanly across phone, tablet and desktop.
- **Lazy loading** — Off-screen images load only when needed, keeping first paint fast.
- **Accessible** — Alt text, focus states and semantic figures for screen readers.
- **No dependencies** — Plain HTML and CSS — open the file and it works.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```


## Validation

```bash
python3 tests/validate.py
```

Checks the page structure, accessibility hooks and colour palette of
`index.html` (no blue or white backgrounds) and fails on insecure links.

## Author

**Ahmed Farag** — Computer & Telecommunication Engineering student, Mansoura National University.
[GitHub](https://github.com/bashmohandes-ahmed) · [Portfolio](https://bashmohandes-ahmedgithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ahmed-f-208266329/)

## License

MIT — see [LICENSE](LICENSE).
