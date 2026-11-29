# Agents

This repository is a Quarto HTML website of visual mathematics notes.
British English. Do not invent formulae, citations, or slides.

## Rules

User rules in `~/.cursor/rules/` apply. The ones that matter here:

| Rule | Use it for |
|------|------------|
| `scientific-writing` | Prose in `.qmd`. Then run the deslop skill on new prose. |
| `latex-scientific` | TikZ figures under `figures/`. LuaLaTeX, Noto Sans, STIX Two Math. Portable SVG for the site. |
| `figure-sources` | Reuse a licensed image, else draw it, else generate it. |
| `graphical-models` | Plate diagrams and `{.tikz}` blocks, if a probabilistic model is drawn. |
| `quarto-presentations` | Callouts, theorem divs, cross-references. |
| `r-python-project` | Scope, data layout, British English. |
| `code-intelligence` | Code questions go to CodeGraph when `.codegraph/` exists. This site has none. |

## Skills

Skills live in `~/.cursor/skills/` and `~/.claude/skills/`. Use these:

| Skill | When |
|-------|------|
| `instagram-carousel` | An `instagram.com/p/` URL, or `/instagram-carousel`. Stills go in `figures/instagram/<owner>-<shortcode>/`. The gallery include is `_includes/galleries/<shortcode>.qmd`. |
| `quarto-website` | `_quarto.yml`, navbar, sidebar, HTML layout. This project is a website, not a book. |
| `deslop` | After substantive edits to `.qmd` prose. Leave maths and labels alone. |
| `data-visualisation` | A ggplot2 chart. Diagrams stay in TikZ. |
| `graphify` | Only if `graphify-out/graph.json` exists. It does not. |

Firecrawl skills are for live web pages. Instagram blocks them. Do not use Firecrawl as the extractor for a post.

## Build

```bash
quarto render
```

HTML only. Output is `docs/`, which is gitignored. GitHub Pages is the Action in `.github/workflows/publish.yml`.
