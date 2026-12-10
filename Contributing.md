# Contributing to the ACIT Training Materials 

Documentation site for Research Infrastructure Engineering training, built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).


## Prerequisites

- Python 3.13
- Git


## Getting started

Clone the repository:

```bash
git clone https://github.com/ACIT-Hub/docs-acit.surrey.ac.uk
cd docs-acit.surrey.ac.uk
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows:

```powershell
venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Serve the site locally:

```bash
mkdocs serve
```

Open http://127.0.0.1:8000 in your browser.

## Contributing

Create a new branch:

```bash
git checkout -b your-branch-name
```

Make your changes — add or edit `.md` files under `docs/`. If you add a new page, add it to the `nav` section in `mkdocs.yml`.

Preview locally:

```bash
mkdocs serve
```

Commit and push:

```bash
git add .
git commit -m "Brief description of changes"
git push origin your-branch-name
```

Open a pull request on GitHub and request at least 1 reviewer.


