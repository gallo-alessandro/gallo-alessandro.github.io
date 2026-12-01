# gallo-alessandro.github.io

Personal academic website of Alessandro Gallo, live at **https://gallo-alessandro.github.io**.
Built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll). The template's own documentation is kept in [`docs/`](docs/README.md).

## Where each part of the site lives

| What you want to change                          | File to edit                                                                                                    |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Bio text, subtitle, address under the photo      | [`_pages/about.md`](_pages/about.md)                                                                            |
| Photo                                            | replace `assets/img/prof_pic.jpg` (keep the file name)                                                          |
| Icons at the bottom (email, LinkedIn, GitHub, …) | [`_data/socials.yml`](_data/socials.yml)                                                                        |
| Publications page                                | [`_bibliography/papers.bib`](_bibliography/papers.bib) (BibTeX)                                                 |
| Papers listed on the home page                   | add `selected = {true}` to the entry in `papers.bib`                                                            |
| CV page                                          | [`_data/cv.yml`](_data/cv.yml)                                                                                  |
| CV PDF (download button, currently disabled)     | put the PDF in `assets/pdf/` and add `cv_pdf: /assets/pdf/<file>.pdf` to `_pages/cv.md` and `_data/socials.yml` |
| Name, site description, favicon, global options  | [`_config.yml`](_config.yml) (top section)                                                                      |
| Menu order of pages                              | `nav_order:` at the top of each file in [`_pages/`](_pages/)                                                    |

Rules of thumb:

- `.yml` files are indentation-sensitive: use spaces, never tabs, and keep items aligned with their neighbours.
- Text between the two `---` lines at the top of a page is settings (YAML); everything below is the page content (Markdown).
- In `papers.bib`, `note = {Under review}` prints the review status; remove it once the paper is accepted and add `volume`, `pages`, `doi`.

## Workflow

1. **Preview locally.** In this folder run `docker compose up`, open <http://localhost:8080>, and edit files: the page reloads on save
   (changes to `_config.yml` take a few extra seconds because the server restarts). Stop with `Ctrl+C`, then `docker compose down`.
2. **Save a version.** `git add -A` then `git commit -m "short description of the change"`.
3. **Publish.** `git push`. GitHub Actions ("Deploy site", in the repository's _Actions_ tab) rebuilds the site; it is live about 3 minutes later.
   A red cross on "Deploy site" means the live site was **not** updated: open the run to see the error.

Do not keep this folder inside Google Drive / iCloud / OneDrive: sync clients corrupt git repositories.
