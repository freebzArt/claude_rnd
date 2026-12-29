# Word cards

Flash cards for words highlighted while reading. One file, `index.html`, with no build step and no dependencies beyond two web fonts.

- **Word**, **Word + meaning** or **Quiz** (ten multiple-choice questions a round).
- **Define** asks Claude (Haiku) for a short definition of the word typed, on the viewer's own account. Only inside Claude.
- **Learned** takes a word out of practice but keeps it in the list.
- Words are grouped by month and, optionally, by what was being read.

## Where the words live

- Opened as a Claude artifact: in the artifact's private database, one document per word under `words/`. The artifact must declare `db`, `downloads` and `sample`.
- Opened anywhere else: in that browser's `localStorage`.

No personal word list is committed here.

A word is `{w, d, when, book, learned, at}`: word, meaning, `"2026"` or `"2026-03"`, what was being read, whether it is learned, and a sort number.

## Text format

Back up writes this, and "Paste a list" reads it back without loss. Headings are optional.

```
# March 2026 · Middlemarch
Laity - lay people as distinguished from professionals

# 2026 (learned)
Derision - ridicule or mockery
```

Words already in the list are skipped when pasting.
