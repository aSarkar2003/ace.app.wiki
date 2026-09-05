# Zensical Documentation

Zensical is planned for the ACE documentation website. The GitHub Wiki remains the collaborator handbook, while Zensical can become the published documentation site.

Official documentation: [https://zensical.org/docs/](https://zensical.org/docs/)

## Why Zensical

Planned uses:

- Structured Markdown documentation
- Navigation
- Local preview
- Static builds
- Publishing through GitHub Actions
- GitHub Pages
- Future custom domain

## Setup Instructions

These commands are setup instructions for the future Zensical documentation issue. Verify against the official Zensical docs before changing repository files.

```bash
python -m pip install zensical
zensical new .
zensical serve
zensical build
```

Verification notes as of 2026-09-06:

- PyPI lists `zensical` as installable with `pip` and requiring Python 3.10 or newer.
- Official Zensical usage docs document `zensical serve` for local preview.
- Official Zensical usage docs document `zensical build` for static site generation.

Current: the Zensical documentation site is planned, not yet implemented in ACE.
