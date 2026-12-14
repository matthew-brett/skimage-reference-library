# skimage-refs

These are reference papers for algorithms implemented in scikit-image.

Assume all these papers are copyright reserved by their authors or their
publishers.  Do not share.

The PDFs live in the Zotero group library
<https://www.zotero.org/groups/6683409/skimage/library>.  Zotero stores the
PDF bytes.  This repository stores the bibliography and the sync state, and
[zotsync](https://github.com/scikit-image/zotsync) keeps the two in step.
`zotsync pull` writes local copies of the PDFs into `papers/`, which git
ignores.

* `zotsync.toml` — the Zotero library and the local paths `zotsync` uses.
* `library.bib` — BibTeX for the library's top-level items.
* `.zotsync-state.json` — library version and attachment → path map.
  Written by `zotsync`.
* `papers/` — one local PDF per stored Zotero attachment.  Git ignores this
  directory.
* `requirements.txt` — installs `zotsync`.

## Setup

Install `zotsync` into a pyenv virtualenv pinned to this directory:

```bash
pyenv virtualenv skimage-refs
echo skimage-refs > .python-version   # Ignored by git; overrides any parent pin.
pip install -r requirements.txt
pyenv rehash
```

Without pyenv, install `zotsync` as a command on your `PATH`:

```bash
uv tool install git+https://github.com/scikit-image/zotsync
# or
pipx install git+https://github.com/scikit-image/zotsync
```

`zotsync add` reads DOIs from PDFs with `pdftotext` from poppler
(`brew install poppler`, or your system's `poppler-utils` package).

Create a Zotero API key with read, write, and file access to the skimage
group (<https://www.zotero.org/settings/keys/new>, under "Per Group
Permissions").  Either export it as `ZOTERO_API_KEY`, or store it in
`.git/zotero-api-key`.  That path is inside `.git`, so `git add` rejects it.
`umask 077` makes the file mode `600`:

```bash
umask 077
# paste the key into the terminal after running command below, press Enter.
read -s ZOTERO_API_KEY
printf '%s\n' "$ZOTERO_API_KEY" > .git/zotero-api-key
unset ZOTERO_API_KEY
```

Then download the PDFs:

```bash
zotsync pull
```

To send a contact address to doi.org, Crossref and OpenAlex when adding
papers, set `email` in `zotsync.toml`.  The file is committed, so the address
is shared with everyone who clones this repository.

## Use

```bash
zotsync pull                 # Download attachments, refresh library.bib.
zotsync add paper.pdf        # Read the DOI, upload, then pull.
zotsync add paper.pdf 10.1109/TIP.2004.823819
zotsync mv old.pdf new_name.pdf
zotsync mv papers/old.pdf --from-bib
zotsync keys                 # Write local bib keys into Zotero, then rebuild.
zotsync browse               # Open the Zotero library in the default browser.
```

`zotsync pull` and `zotsync add` commit `library.bib` and
`.zotsync-state.json` when they change.  Put PDFs waiting to be added in
`to_add/`, which git also ignores.  See the
[zotsync README](https://github.com/scikit-image/zotsync#readme) for the
details of each command.
