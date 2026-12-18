# Minh Kieu's website

Personal academic website, built with [Hugo](https://gohugo.io) and the
[Hugo Blox Academic CV](https://github.com/HugoBlox/theme-academic-cv) template.
GitHub Actions builds the site and publishes it to GitHub Pages every time `master` changes.

## Where things are

| What | Where |
| --- | --- |
| Name, photo, bio, links, education, jobs, awards | `data/authors/me.yaml` (photo: `assets/media/authors/me.jpg`) |
| Home page sections | `content/_index.md` |
| Publications (one folder per paper) | `content/publications/` |
| Research projects | `_research.csv`, then run `python3 _build_research.py` |
| Research page intro and themes | `content/projects/_index.md` |
| Talks (one folder per talk) | `content/events/` |
| Blog posts | `content/blog/` |
| Teaching | `content/teaching.md` |
| CV page | `content/experience.md` (PDF: `static/cv.pdf`) |
| Menu | `config/_default/menus.yaml` |
| Site settings (colours, search, footer) | `config/_default/params.yaml` |
| Files served as they are (slides, papers, videos, figures) | `static/` (e.g. `static/papers/x.pdf` is served at `/papers/x.pdf`) |

## Common tasks

**Add a paper.** Copy any folder in `content/publications/`, rename it, and edit `index.md`.
Set `featured: true` to show it under "Selected publications" on the home page.
Put a PDF in `static/papers/` and link it with `links: [{type: pdf, url: /papers/name.pdf}]`.

**Add a talk.** Copy a folder in `content/events/` and edit it.

**Add a blog post.** Create `content/blog/<year>-<name>/index.md` with `title` and `date`.

**Update projects.** Edit `_research.csv`, then run `python3 _build_research.py`.

## Preview on your computer

Needs [Hugo extended](https://gohugo.io/installation/) 0.162.1 or later, Go and Node.js 22 with pnpm:

```
pnpm install
hugo server
```

Then open http://localhost:1313.
