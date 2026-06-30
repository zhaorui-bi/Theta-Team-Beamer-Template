# Theta Team Beamer Template

A clean 16:9 Beamer presentation template for Theta Team talks, with Theta Team branding, a title page, outline page, compact footer, and acknowledgements slide.

## Features

- 16:9 presentation layout.
- Monash University and Theta Team title page branding.
- Minimal frame title rule and compact footer.
- Built-in outline and acknowledgements frames.
- Shared theme package in `theta_team_beamer.sty`.
- Example slides for bullets, equations, blocks, and tables.
- XeLaTeX-friendly Chinese font setup.

## Files

- `document.tex`: main presentation file. Edit title, author, institute, date, sections, and slides here.
- `theta_team_beamer.sty`: visual template package. It controls fonts, colors, title page, footer, blocks, tables, listings, and helper commands.
- `logo/`: required Monash and Theta Team logo assets.
- `fig/`: optional figure assets.
- `LaTeX.bib`: optional bibliography file.

## Requirements

- TeX Live or MacTeX.
- XeLaTeX.
- `latexmk`.

## Compile

```bash
latexmk -xelatex -outdir=build document.tex
```

The generated PDF will be placed in `build/document.pdf`.

## Quick Start

Edit the metadata in `document.tex`:

```tex
\title[Short Title]{Presentation Title}
\subtitle{Presentation Subtitle}
\author[Author Name]{Author Name}
\institute[Monash / Theta Team]{Monash University \quad | \quad Theta Team AI + Medicine}
\date{\today}
```

Then replace the example frames with your own content.

## Common Commands

- `\ThetaTitlePage`: insert the formal title page.
- `\ThetaOutlineFrame`: insert the table of contents.
- `\ThetaHighlight{...}`: highlight important keywords with the template color.
- `\ThetaAcknowledgementsFrame`: insert the final acknowledgements page.
- `\ThetaEnableSectionPages`: optional command for inserting a divider page at each section.

## Aspect Ratio

The template currently uses standard widescreen mode:

```tex
\documentclass[aspectratio=169]{beamer}
```

For MacBook-native full-screen preview, you can switch to `aspectratio=1610`.
