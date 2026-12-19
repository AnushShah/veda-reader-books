# Veda Reader books

The book files for Veda Reader, an offline Android reader for Śrīla Prabhupāda's books as vedabase.io publishes them.

The app downloads these files itself, from this repository's latest release. Each release holds every book (`.vrbook`), the shelves (`catalog.vrcat`) and the list of books (`index.json`, signed in `index.sig`). Every file is signed, and the app refuses any file its own key didn't sign.

This repository holds releases only. The texts are never altered.
