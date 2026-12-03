# Local preview

This tree lives at `aosptree/Documentation`. Published site (interim):
https://blissos.github.io/Documentation/

Canonical GitHub repo: https://github.com/BlissOS/Documentation

## Build / serve

```bash
cd Documentation
python3 -m pip install --user --break-system-packages \
  mkdocs-material mkdocs-glightbox mkdocs-table-reader-plugin
# optional social cards: pip install "mkdocs-material[imaging]"
export PATH="$HOME/.local/bin:$PATH"
mkdocs serve
```

Open the URL MkDocs prints (usually http://127.0.0.1:8000/).

`mkdocs build` writes static HTML under `site/` (gitignored).

CI on `xylobium-x86` / `main` runs `mkdocs gh-deploy` to the `gh-pages` branch.
