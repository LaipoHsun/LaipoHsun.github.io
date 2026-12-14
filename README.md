# LaipoHsun.github.io

Personal academic website of Po-Hsun Lai, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template
and served at <https://laipohsun.github.io>.

## Where to edit

| What                         | File                                   |
| ---------------------------- | -------------------------------------- |
| Name, site URL, settings     | `_config.yml`                          |
| Home page bio and photo      | `_pages/about.md`, `assets/img/`       |
| News on the home page        | `_news/*.md` (one file per item)       |
| Papers on Research page      | `_bibliography/papers.bib`             |
| Work in progress             | `_pages/research.md`                   |
| Project cards                | `_projects/*.md`                       |
| Repositories page            | `_data/repositories.yml`               |
| Email / GitHub / social icons| `_data/socials.yml`                    |
| CV                           | `assets/pdf/Po-Hsun_Lai_CV.pdf`        |

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.
The template's own documentation is in `docs/`.
