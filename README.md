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

## Adding a course paper to Projects

1. Copy `templates/paper-project.md` to `_projects/<short-name>.md` and fill in the front matter (the lines between the two `---`).
   `code`, `line` and `category` decide which line and station it joins; `github` adds the Code button and the GitHub icon on its card.
2. Put the paper at `assets/pdf/projects/<short-name>.pdf` and the main figure at `assets/img/projects/<short-name>/main.png`.
3. Add the repository to `_data/repositories.yml` under `github_repos` (for example `- LaipoHsun/<repo-name>`).
4. Commit and push. The Applied microeconomics line appears on the projects page as soon as its first project exists.

Research papers (publications, working papers, work in progress) live in `_data/research.yml` instead.
