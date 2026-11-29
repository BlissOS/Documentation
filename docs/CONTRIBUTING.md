# Contributing to Bliss OS Documentation

Thanks for helping. Two documents apply to every contribution:

1. [Code of Conduct](CODE_OF_CONDUCT.md)
2. [BlissLabs Contributor License Agreement](https://github.com/BlissRoms-x86/website/blob/master/CLA.md)

We will not merge original work until the CLA is signed. If you contribute as an employee, your company must also send the Corporate CLA to **contact@blisslabs.org**.

This page covers documentation contributions. For platform code and drivers, see [Development](development/README.md) and [blissos.org/contribute](https://blissos.org/contribute.html).

## Contributor License Agreement

Bliss OS is part of the BlissLabs ecosystem. Documentation counts as a Contribution under the same CLA as code.

**Full text:** [CLA.md on BlissRoms-x86/website](https://github.com/BlissRoms-x86/website/blob/master/CLA.md)

Key points (read the full document before you sign):

- You keep your copyright.
- You grant BlissLabs a license to ship your work under GPLv3 (or later) and, where needed, to sublicense commercial exemptions via Bliss Co-Labs Inc. / Navotpala Tech.
- Merged public work stays public under an OSI-approved license (GPLv3 or later). That is the FOSS Pledge in the CLA.
- You grant a patent license for claims necessarily infringed by your contribution.

### How to sign

On a pull request, when the CLA Assistant comments, reply with exactly:

```text
I have read the CLA Document and I hereby sign the CLA
```

Signatures are stored once in the central BlissLabs signatures repo. You do not need to resign for every tree after that.

Corporate contributors: signing with your personal GitHub account is not enough when the work was done as an employee. Complete the Corporate CLA section of [CLA.md](https://github.com/BlissRoms-x86/website/blob/master/CLA.md) and email it to **contact@blisslabs.org**.

!!! note "CLA Assistant on BlissOS"
    The CLA document already applies to Bliss OS. The GitHub Actions bot that posts the sign comment is already live on **los-tv-x86** and **Bliss-Bass** (and managed via [BlissRoms-x86/org-tools](https://github.com/BlissRoms-x86/org-tools)). It is **not** on the BlissOS organization yet. Until that rollout, maintainers may ask you to confirm the CLA by comment or by email. Prefer signing with the exact phrase above so the bot can pick it up later; signatures still land in the shared BlissLabs signatures repo.

Third-party or upstream material that is not your original work must be marked per the CLA. Do not mix it into an unsigned original patch.

## Talk to us first

- Matrix: [#blissos:matrix.org](https://matrix.to/#/#blissos:matrix.org)
- Development Telegram: [t.me/androidgenericpc](https://t.me/androidgenericpc)
- Feedback hub: [Feedback](feedback/README.md)

Say what you want to fix or add. Small, reviewable PRs beat large unsolicited rewrites.

## What to prioritize

- Unanswered FAQ items and empty or thin Configuration pages
- Install, Recovery, Google apps, and MicroG accuracy for the current generation
- Screenshots and hardware notes that can feed [tested.blissos.org](https://tested.blissos.org/)
- Typos, broken links, and outdated UI labels

Older generation docs remain on [docs.blissos.org](https://docs.blissos.org/) until this rewrite replaces them.

## House style

- Short sentences. Real UI labels from the product.
- No decorative em or en dashes. Prefer commas, periods, or parentheses.
- No emoji in tables or as section decoration.
- Prefer “you” for user steps. Prefer active voice.
- Do not invent Settings keys or feature names. Cross-check against the tree or a device.
- Credit upstreams honestly (AOSP, Lineage, Mesa, Calamares, Bass-Core, and so on). Do not strip authorship.

## Local setup (MkDocs)

We use [MkDocs](https://www.mkdocs.org/) with the [Material](https://squidfunk.github.io/mkdocs-material/) theme. Pages are Markdown under `docs/`. Navigation is `mkdocs.yml` at the repo root.

### Install dependencies

You need Python 3, pip, and a virtual environment.

On Debian/Ubuntu:

```bash
sudo apt-get install python3 python3-pip python3-venv
```

### Clone the documentation repo

```bash
git clone git@github.com:BlissOS/Documentation.git Documentation
cd Documentation
```

Until [BlissOS/Documentation](https://github.com/BlissOS/Documentation) is published, work from the `Documentation/` tree inside a Bliss OS aosptree checkout instead.

### Virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install MkDocs and plugins

```bash
pip install mkdocs-material mkdocs-glightbox mkdocs-table-reader-plugin
# optional social cards:
# pip install "mkdocs-material[imaging]"
```

### Edit and preview

1. Edit Markdown under `docs/`.
2. Add or adjust nav entries in `mkdocs.yml` when you add a page.
3. Preview:

```bash
mkdocs serve
```

Open the URL MkDocs prints (usually `http://127.0.0.1:8000/`).

Or build static HTML:

```bash
mkdocs build
```

That writes `site/` (gitignored). Open `site/index.html` in a browser if you prefer a static check.

## Submit a pull request

1. Read the [Code of Conduct](CODE_OF_CONDUCT.md) and the [CLA](https://github.com/BlissRoms-x86/website/blob/master/CLA.md).
2. Use an honest git author name and email. Do not strip credit from copied upstream text.
3. Keep the diff scoped. One topic per PR when you can.
4. Open a pull request against the docs branch once the BlissOS remote is published.
5. Sign the CLA when the bot (or a maintainer) asks, using the exact phrase in [How to sign](#how-to-sign).

More on priorities and related links: [Contribute to the Documentation](development/contribute-to-the-documentation.md).

## Related

- [Code of Conduct](CODE_OF_CONDUCT.md)
- [BlissLabs CLA](https://github.com/BlissRoms-x86/website/blob/master/CLA.md)
- [Contribute on blissos.org](https://blissos.org/contribute.html)
- [Licensing](https://blissos.org/licensing.html) (product / proprietary components; not a CLA workaround)
- [Obtain the source](development/obtain-source-and-build.md)
- [Feedback](feedback/README.md)
