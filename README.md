# markdown-notes

Store, search, and export markdown notes.

## Usage

```bash
python3 -c "from notes import *; s=NotesStore('notes'); print(s.create('Plan', 'ship it')); print(s.list())"
python3 -c "from notes import *; s=NotesStore('notes'); print(s.append('plan', 'more detail'))"
python3 -c "from notes import *; s=NotesStore('notes'); print(s.rename('plan', 'New Plan'))"
python3 -c "from notes import *; s=NotesStore('notes'); print(s.copy('plan', 'Plan Backup'))"
python3 -c "from notes import *; s=NotesStore('notes'); print(s.titles()); print(s.delete('plan'))"
```

## Features

- One markdown file per note with slugified names
- Rename notes without overwriting existing files
- Copy notes with NotesStore.copy(slug, new_title)
- Append to notes with NotesStore.append(slug, body)
- Delete notes with NotesStore.delete(slug)
- List slug-to-title pairs with NotesStore.titles()
- Case-insensitive full-text search
- Note, word, character, and byte totals with NotesStore.stats()
- Back up all notes with export_all(store, dest)

## Tests

```bash
python3 -m unittest -q
```

## Additional API

- `NotesStore.word_count(slug)` counts the words in a note.

## License

MIT
