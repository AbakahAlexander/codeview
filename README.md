# Codeview

Local-first, IDE-independent code explorer powered by SCIP indexes.

Point it at a project, open from entry points, follow call sites and definitions.

No cloud. No AI. No IDE required.

![Codeview showing expanded callers and callees, with the call to _index_go highlighted above its definition](docs/assets/codeview.png)

**Docs:** [abakahalexander.github.io/codeview](https://abakahalexander.github.io/codeview/)

## Quick start

Install Python 3.10+, Git, `pipx`, and the [tools for your language](docs/install.md). Codeview uses `npm` to fetch Python and JS/TS indexers. For C/C++ on Windows, start Docker Desktop first.

In your project directory, install and start Codeview.

```bash
pipx install 'git+https://github.com/AbakahAlexander/codeview.git'
codeview serve .
```

Open <http://127.0.0.1:8765>. Codeview reuses an up-to-date index or builds one in the background. Start at an entry point or search for a symbol. Click `+` to expand callers and callees, then select a call to see the call site and definition.

To explore a remote repository, pass its URL. Codeview uses your Git credentials for private repositories.

```bash
codeview serve https://github.com/OWNER/REPO
```

## Upgrade

Stop Codeview and clear stale indexes before reinstalling. **`codeview doctor --purge` deletes all data in `~/.codeview/`**, including indexes, caches, and downloaded tools.

```bash
codeview doctor --purge
pipx uninstall codeview
pipx install 'git+https://github.com/AbakahAlexander/codeview.git'
```

## Uninstall

```bash
codeview doctor --purge
pipx uninstall codeview
```

## Docs (contributors)

Docs are MkDocs + Material. Not installed with the CLI.

```bash
pip install -e '.[docs]'
mkdocs serve
```

GitHub Pages deploys from `main` via Actions.

## License

MIT
