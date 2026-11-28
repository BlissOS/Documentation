# Local preview (Phase A)

This tree lives at `aosptree/Documentation` for review before any push to BlissOS org.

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

## Not for Phase A

- Do not push to `BlissOS/Documentation` yet.
- Do not add this project to `blissos.xml` until local sign-off.
