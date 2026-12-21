# hec-steen.github.io

Source for https://hectorsteenbergen.com, built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).
Every push to `master` rebuilds and publishes the site through GitHub Actions.

## Editing

- **Home page:** `docs/index.md` (intro, about, services, recent work, contact)
- **Publications:** `docs/publications.md`
- **Styles:** `docs/stylesheets/extra.css`
- **Images and files:** `docs/assets/images/`, `docs/assets/files/` (CV PDF)

To add a project, copy one list item in the `grid cards work` block of `docs/index.md`.
To add a publication, copy one list item in `docs/publications.md`.
Placeholder links are kept inside `<!-- -->` comments; fill in the URL and remove the comment markers.

## Preview locally

```
pip install "mkdocs>=1.6,<2" "mkdocs-material>=9.6,<10"
mkdocs serve
```

`_archive/` holds the old blog posts and pages; it is not part of the site.
