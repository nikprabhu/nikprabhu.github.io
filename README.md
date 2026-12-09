# Nikhil Prabhu — personal website

Source code of my personal academic website: **[nikprabhu.github.io](https://nikprabhu.github.io)**

I am a postdoctoral researcher at KU Leuven (Departments of Computer Science and Materials Engineering), working on computational materials science: multiscale and multiphysics modeling, crystal plasticity, and X-ray diffraction-based characterization.

## What's on the site

- **About** — a short introduction and selected publications
- **Publications** — journal articles and PhD thesis, with links to DOIs and open-access versions
- **CV** — education, experience, skills and awards, plus a downloadable PDF

## Where the content lives

| Content                  | File / folder                     |
| ------------------------ | --------------------------------- |
| About page               | `_pages/about.md`                 |
| Publications             | `_bibliography/papers.bib`        |
| Publication cover images | `assets/img/publication_preview/` |
| CV page                  | `assets/json/resume.json`         |
| CV logos                 | `assets/img/logos/`               |
| CV PDF                   | `assets/pdf/CV.pdf`               |
| Social links             | `_data/socials.yml`               |
| Site settings            | `_config.yml`                     |

## Build and deployment

The site is built with [Jekyll](https://jekyllrb.com/). Every push to `main` is built and published to GitHub Pages by the GitHub Actions workflow in `.github/workflows/deploy.yml`.

To preview locally with Docker:

```bash
docker compose pull
docker compose up
```

Then open <http://localhost:8080>.

## License

The website code is released under the MIT License (see [LICENSE](LICENSE)). The content (text, images and documents) is © Nikhil Prabhu unless stated otherwise.
