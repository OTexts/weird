# That's weird: Anomaly and outlier detection using R

Source files for the open-source textbook by Rob J Hyndman, published at <https://OTexts.com/weird>.

## Building the book

### Dependencies

- [R](https://www.r-project.org/) 4.6.1 or later
- [Quarto](https://quarto.org/) (tested with 1.10)
- [rig](https://github.com/r-lib/rig) 0.12 or later, to install the R packages (see below)
- [Fira Sans](https://github.com/mozilla/Fira), installed as a system font: figures use it via `ragg`
- `make`, `bash` and `perl`, to run the build and post-process the HTML
- [pngquant](https://pngquant.org/), to reduce figures to 256 colours after rendering
- [ffmpeg](https://ffmpeg.org/), to encode the grand tour video in Chapter 9 (only needed when that chapter is re-executed)
- `rsync` and `ssh`, for `make deploy` only

If R packages are compiled from source, some need system libraries, such as libcurl, OpenSSL, libxml2, FreeType, HarfBuzz, FriBidi and GLPK.

The web fonts used on the site (Libron, Fira Sans and Hack) come with the [OTexts Quarto format](https://github.com/OTexts/quarto-otexts) in `_extensions/`, so they need not be installed.

### R packages (rig)

Packages are listed in `rproj.toml` and pinned in `rproj.lock`. They install into `.rvenv/lib`, which any R session started in the project directory uses (set up by `.Renviron` and `.rvenvlib/`).

```bash
rig proj sync         # install from rproj.lock
rig proj add <pkg>    # add a package (<owner>/<repo> for GitHub)
rig proj status       # check the lockfile and library are up to date
make update           # update all packages and the lockfile
```

`rig proj sync` installs packages for the R version recorded in `rproj.lock`, installing that R if necessary. Quarto uses the default R (the first on your PATH), which must have the same minor version, e.g. 4.6. To move to a new R release, install it, make it the default with `rig default <version>`, then run `make update`.

### Quarto

```bash
quarto render --to otexts-html            # whole book, into _book/
quarto render intro.qmd --to otexts-html  # one chapter
quarto preview                            # live preview
```

Always use `--to otexts-html`; plain `--to html` drops the OTexts styling. The post-render script (`htmlreplace.pl`, pngquant) runs automatically.

### Makefile

| Target          | Does                                                          |
|-----------------|---------------------------------------------------------------|
| `make build`    | Full render (default). Skips if no sources changed since last build |
| `make preview`  | `quarto preview`                                              |
| `make update`   | Update the OTexts extension and the R packages                |
| `make deploy`   | Build, then rsync `_book/` to otexts.com/weird                |
| `make clean`    | Remove `_book`, `_freeze`, `*_cache`, `*_files`               |

Run `make clean` after updating R packages or data, as chunk output is cached in `_freeze/` and `<chapter>_cache/`.
