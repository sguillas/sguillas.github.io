# sguillas.github.io

Personal academic website of Serge Guillas, built with Jekyll and the AcademicPages template.

## Deploying (one-off)
1. In the repository on GitHub: Settings -> Pages -> Build and deployment -> Source: **GitHub Actions**.
2. Push to `master` (or `main`). The workflow in `.github/workflows/jekyll.yml` builds and publishes the site.
3. Check progress in the Actions tab. The site is at https://sguillas.github.io

## Editing
- Site details and sidebar links: `_config.yml`
- Menu: `_data/navigation.yml`
- Home page: `_pages/about.md` (a commented-out News block is ready to uncomment)
- Publications: one file per paper in `_publications/`
- Teaching: `_teaching/`. Talks: `_talks/` (add `- title: "Talks"  url: /talks/` to the menu when you have some)
- Profile photo: replace `images/profile.png`. CV PDF: add `files/cv.pdf` and link it in `_pages/cv.md`
