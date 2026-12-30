# Ground Control pages of the documentation site

This folder is the Ground Control section of the APX documentation site, as it is published:
every `*.md` here is a page of the section, `plugins/<name>.md` is the page of a plugin and
`assets/` holds the pictures.

A push to the `docs-site` branch that changes this folder copies it to the repository of the site
(`src/content/gcs` there), which then builds and publishes the site: see
`.github/workflows/docs-site.yml`. A file removed here is removed from the site too. This
`README.md` is not copied.

Links to pages of the other sections of the site are written as they work on the site, such as
`../ap/shiva.md`: those pages are not in this repository.
