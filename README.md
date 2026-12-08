# shamy — Arabic text, numbers and dates in pure Python

Ten small libraries. No dependencies, no models to download, MIT, Python 3.8 and up.
Each one solves a problem you hit the day your data is Arabic.

```bash
pip install shamy-huruf shamy-jadwal shamy-hijri shamy-arabic-nlp
```

## Start with the problem you have

| You have | Use |
| --- | --- |
| Arabic text that will not match in search because of hamza and alef spellings | [shamy-huruf](https://github.com/omarelshamy25x/shamy-huruf) |
| Latin chat Arabic to convert back to Arabic script | [shamy-arabic-nlp](https://github.com/omarelshamy25x/shamy-arabic-nlp) |
| A Hijri date to convert, or to print in Arabic | [shamy-hijri](https://github.com/omarelshamy25x/shamy-hijri) |
| A CSV that shows `?????` when Excel opens it | [shamy-jadwal](https://github.com/omarelshamy25x/shamy-jadwal) |
| A table where the Arabic column drifts | [shamy-jadwal](https://github.com/omarelshamy25x/shamy-jadwal) |
| Vowel marks to count, order or strip | [shamy-tashkeel](https://github.com/omarelshamy25x/shamy-tashkeel) |
| Text typed on the wrong keyboard layout | [shamy-tashih](https://github.com/omarelshamy25x/shamy-tashih) |
| Digits in any script, numbers written out in Arabic | [shamy-arqam](https://github.com/omarelshamy25x/shamy-arqam) |
| "3 days ago" in Egyptian Arabic | [shamy-waqt](https://github.com/omarelshamy25x/shamy-waqt) |
| The stem of a word once the clitics are off | [shamy-taqsim](https://github.com/omarelshamy25x/shamy-taqsim) |
| Arabic punctuation and the spacing around it | [shamy-tarqim](https://github.com/omarelshamy25x/shamy-tarqim) |

## The whole family

Every package is on PyPI under the same name as its repository.

| Package | What it does | Install |
| --- | --- | --- |
| [shamy-arabic-nlp](https://github.com/omarelshamy25x/shamy-arabic-nlp) | Normalization, Arabizi to Arabic, dialect classifier baseline | `pip install shamy-arabic-nlp` |
| [shamy-huruf](https://github.com/omarelshamy25x/shamy-huruf) | Fold spellings, build the search key you dedupe on | `pip install shamy-huruf` |
| [shamy-tashkeel](https://github.com/omarelshamy25x/shamy-tashkeel) | Name, count, order and strip vowel marks | `pip install shamy-tashkeel` |
| [shamy-tashih](https://github.com/omarelshamy25x/shamy-tashih) | Repair text typed on the wrong keyboard layout | `pip install shamy-tashih` |
| [shamy-tarqim](https://github.com/omarelshamy25x/shamy-tarqim) | Arabic punctuation and the spacing around it | `pip install shamy-tarqim` |
| [shamy-taqsim](https://github.com/omarelshamy25x/shamy-taqsim) | Peel clitics off a word so search matches the stem | `pip install shamy-taqsim` |
| [shamy-arqam](https://github.com/omarelshamy25x/shamy-arqam) | Digits in any script, Arabic separators, numbers in words | `pip install shamy-arqam` |
| [shamy-hijri](https://github.com/omarelshamy25x/shamy-hijri) | Umm al-Qura Hijri to Gregorian and back, 1343-1500 AH | `pip install shamy-hijri` |
| [shamy-waqt](https://github.com/omarelshamy25x/shamy-waqt) | Relative time in Egyptian Arabic, both ways | `pip install shamy-waqt` |
| [shamy-jadwal](https://github.com/omarelshamy25x/shamy-jadwal) | Tables that line up with Arabic, CSV that Excel opens | `pip install shamy-jadwal` |

## Recipes

### A CSV that Excel opens without turning Arabic into `?????`

Excel on Windows reads the system code page unless the file starts with a UTF-8 byte order mark.

```python
from shamy_jadwal import write_csv, read_csv

write_csv("names.csv", [["محمد", "3"], ["علي", "12"]], headers=["الاسم", "العدد"])
rows = read_csv("names.csv")     # detects UTF-8, a BOM, or the legacy cp1256 export
```

The standard-library equivalent is `open(path, "w", encoding="utf-8-sig", newline="")` with
`csv.writer`. Reach for `shamy_jadwal` when you also want `\r\n` line endings and reading back the
`cp1256` files older Arabic exports produce.

### A table where the Arabic column lines up

Character count is not display width: a vowel mark is one code point and zero cells, a CJK
character is one code point and two cells.

```python
from shamy_jadwal import width, table

width("مُحَمَّد")   # 4 — the marks take no room
print(table([["محمد", "3"], ["علي", "12"]], headers=["name", "n"], aligns=["left", "right"]))
```

```
name   n
────  ──
محمد   3
علي   12
```

### Two spellings of the same name that will not match

```python
from shamy_huruf import same, search_key

same("إبراهيم", "ابراهيم")        # True
search_key("  محمدٌ   علي  ")     # 'محمد علي' — the string to index
```

### Latin chat Arabic to Arabic script

```python
from shamy_arabic import arabizi_to_arabic, is_arabizi

is_arabizi("ana 3ayez a2ol 7aga")        # True
arabizi_to_arabic("ezayak ya 7abibi")    # 'ازيك يا حبيبي'
```

### A Hijri date, and the same date in Arabic

```python
import datetime as dt
from shamy_hijri import to_hijri, to_gregorian

h = to_hijri(dt.date(2024, 3, 11))
h.format()                          # '1 Ramadan 1445 AH'
h.format("ar")                      # '1 رمضان 1445 هـ'
to_gregorian(1446, 1, 1)            # datetime.date(2024, 7, 7)
```

From a shell: `python -m shamy_hijri --today` prints today in both calendars.

Umm al-Qura is the Saudi civil calendar. Local moon sighting can differ by a day, so this is a
calendar conversion, not a religious ruling.

## How these libraries are written

- **Pure Python, no dependencies.** Every one of them installs with `pip` and nothing else.
- **Honest limits.** Each README has a section on what the library does not do, so you find out
  before you build on it, not after.
- **MIT.** Use them at work.

Contributions are welcome. Most repositories keep `good first issue` and `help-wanted` labels, and
issues get answered. To reach me, open an issue on any repository.
