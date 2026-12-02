# patchdiary

**Every applied patch appends a diary the next agent must load before it edits.**

Every applied patch appends a diary entry. The next context load returns the whole diary.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_patchdiary.py
```

## API

`apply_patch`, `next_context`

## License

MIT
