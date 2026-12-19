# Veda Reader books

The book files for Veda Reader, an offline Android reader for Śrīla Prabhupāda's books as vedabase.io publishes them. The texts are never altered.

This repository holds releases only, no code. The app downloads the books itself; readers never need to come here.

## Where the app gets the books

```
https://github.com/AnushShah/veda-reader-books/releases/latest/download/
```

This address always means the newest release, so the app keeps it for good. A file's name follows it, for example `…/latest/download/index.json`. It is the app's main book host (`book-hosts.txt`); a mirror may follow later.

## What a release holds

Each release is one edition of every book, made by `vr publish` and `vr sign-index` (the book format's §12):

| File | What it is |
|---|---|
| `index.json` | the list of books: code, version, size, SHA-256, and a `serial` that rises with every release |
| `index.sig` | the list's signature |
| `catalog.vrcat` | the shelves and spelling groups |
| `<code>@<version>.vrbook` | one book each |

Every file is signed with the book key `veda-2027`. The app checks each signature against the keys it ships with and refuses anything else.

## Releases

| Release | Serial | Books | Notes |
|---|---|---|---|
| `books-1` (2026-12-19) | 1 | 39 | The first release. `vr check`: 0 errors, 0 warnings; a practice run with the test key passed first; every file was downloaded back from the address above and matches what was signed. |
