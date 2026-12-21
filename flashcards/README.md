# Flashcards

Anki cards for what helps you reason or spot a mistake. Anything you would look up is `p3`: searchable, not
reviewed. Sync them into Anki (close Anki first):

```sh
python tools/nzu/anki/sync_anki.py --suspend-reference --dry-run
python tools/nzu/anki/sync_anki.py --suspend-reference
```

Cards go under the **NZ Course Template** deck. The file format and priority tags (`p1` know cold, `p2` understand,
`p3` reference) are in `tools/nzu/anki/README.md`. Number folders and files by learning order.
