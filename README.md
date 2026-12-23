# Hide and Run — update site

What the game reads when it updates itself. Not meant to be browsed by people.

- `version.json` — what the current build is, and every shipped file cut into pieces
- `chunks/<first two of the hash>/<hash>.z` — each distinct piece, zlib-compressed,
  stored once

The game works out which pieces it is missing, fetches only those, and swaps the
files in without being downloaded again. A typical build costs a tester two to
five megabytes instead of 402.

Point a copy of the game at <https://crust4real.github.io/hide-and-run-updates>
through **UPDATE FROM** on the start menu.

Rebuilt by `Scripts/make_update.py` in the game project. Only the current build's
pieces are kept here, so this stays around 700 MB rather than growing forever.
