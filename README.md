# Celeste Template

Based on the wonderful [Celeste](https://github.com/nicoelayda/celeste) by @nicoelayda.

## Development

Any changes to the CSS should be made to the SCSS files in `_sass/` and compiled using `Sass.jl` as follows:

```julia
Sass.compile_file("style.scss", "../_css/celeste.min.css"; output_style = Sass.compressed)
```

All the `Franklin.jl` related changes are in `_sass/adjust.scss`

## Updating publications

With Python 3.8 or newer and Pandoc installed, run this from the site root after updating the CV.

```sh
python3 .github/scripts/generate-publications.py "/path/to/CV.tex" > publications.md.tmp &&
  mv publications.md.tmp publications.md
```

The script follows the `\nocite` order in the CV's publications section and reads the corresponding BibTeX records. Franklin builds the resulting Markdown with its usual workflow.
