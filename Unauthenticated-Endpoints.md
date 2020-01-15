## Unauthenticated Endpoints

All functionality with the unauthenticated API are exposed exclusively through the `subwinder.base` and `subwinder.lang` modules.

### `subwinder.base` module

This contains solely the `SubWinder` class with the following methods.

```python
from subwinder.base import SubWinder
```

#### `SubWinder.__init__()`

 `SubWinder`'s constructor takes no values.

```python
sw = SubWinder()
```

#### `sw.get_languages()`

Languages for opensubtitles.org seem to follow the [ISO 639-1 and ISO 639-2/B](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language specifications. This method returns a list of the supported language codes in tuples consisting of the 2 letter, 3 letter, and long form for each language.

```python
sw = SubWinder()
assert sw.get_languages() == [
    ("ab", "abk", "Abkhazian"),
    ("af", "afr", "Afrikaans"),
    ...
    ("vi", "vie", "Vietnamese"),
]
```

### `subwinder.lang` module

This module contains an enum `LangFormat` and the global objects `lang_2s`, `lang_3s`, and `lang_longs` that are all `_Lang` classes. The `LangFormat just contains information for converting between the different formats while each of the global objects have the following functionality.

```python
from subwinder.lang import LangFormat, lang_2s, lang_3s, lang_longs
# This is considered private, only used here for demonstration purposes
from subwinder.lang import _Lang

assert type(lang_2s) == _Lang
```

#### `.convert(lang, to_format)`

Converts the provided `lang` from the global object's format to the provided `to_format`.

```python
assert lang_2s.convert("en", LangFormat.LANG_3) == "eng"
assert lang_3s.convert("eng", LangFormat.LANG_LONG) == "English"
assert lang_longs.convert("English", LangFormat.LANG_2) == "en"
```

#### `<lang> in lang_2s` (`.__contains__(<lang>)`)

Checks if `<lang>` is in the listings contained by `lang_2s`, `lang_3s`, or `lang_longs`.

```python
assert "en" in lang_2s
assert "eng" in lang_3s
assert "English" in lang_longs
```

#### `lang_3s[<index>]` (`.__getitem(<index>)`)

Returns the value stored at `<index>` location in either `lang_2s`, `lang_3`, or `lang_longs`.

```python
assert lang_2s[0] == "ab"
assert lang_3s[1] == "afr"
assert lang_longs[-1] == "Vietnamese"
```

#### `iter(lang_longs)` (`.__iter__()`)

Allows for anything that takes an `iter` to use `lang_2s`, `lang_3s`, or `lang_longs`.

```python
assert list(lang_2s) == [
    "ab",
    "af",
    ...
    "vi",
]
for lang in lang_longs:
    ...
```

#### `len(lang_2s)` (`.__len__()`)

```python
assert len(lang_2s) == 88
```