**TODO: this page is still a work in progress**

## Custom Classes

This consists of the classes defined in the `subwinder.info`, `subwinder.media`, and `subwinder.results` modules.

### `subwinder.info` module

This module contains a number of info classes used by the API as well as a helper function to handle building the correct `MediaInfo` derivative automatically.

```python
from subwinder.info import (
    build_media_info,
    UserInfo,
    FullUserInfo,
    Comment,
    MediaInfo,
    MovieInfo,
    TvSeriesInfo,
    EpisodeInfo,
    SubtitlesInfo,
)
```

#### `build_media_info(data, dirname, filename)`

TODO: list params and return type and example

#### `UserInfo`

`dataclass` containing the bare amount of information for a user.

| Member | Type | Description |
| :---: | :---: | :--- |
| `id` | `str` | The user's unique id provided by opensubtitles |
| `nickname` | `str` | The name of the user |

#### `FullUserInfo` derived from `UserInfo`

Contains more thorough information on a user.

| Member | Type | Description |
| :---: | :---: | :--- |
| `downloads` | `int` | The total number of subtitles downloaded by the user |
| `preferred_langauges` | `list<str>` | List of the preferred languages in the 2 letter format |
| `rank` | `str` | The opensubtitles rank of the user|
| `uploads` | `int` | The total number of subtitles uploaded by the user |
| `web_languages` | `str` | The 2 letter language code used for the user on the website |

#### `Comment`

This stores all the information to represent a comment.

| Member | Type | Description |
| :---: | :---: | :--- |
| `author` | `UserInfo` | The author of the comment |
| `comment_str` | `str` | The comment's text |
| `created` | `datetime.datetime` | When the comment was left |

#### `MediaInfo`

This is the base class used for representing several kinds of media returned by the API.

| Member | Type | Description |
| :---: | :---: | :--- |
| `dirname` | `str` | The optional directory of the original media searched for |
| `filename` | `str` | The opitonal filename of the original media file searched for |
| `imdbid` | `str` | The imdbid for the media |
| `name` | `str` | The name of the media |
| `year` | `int` | The year the media was released |

#### `MovieInfo` derived from `MediaInfo`

This class represents a movie returned by the API. The members are identical to `MediaInfo` with the extra context that it's specifically for a movie.

_Members are identical to `MediaInfo`_

#### `TvSeriesInfo` derived from `MediaInfo`

Much like `MovieInfo` this class represents a TV series returned by the API. The members are again identical to `MediaInfo` with the extra context that it's specifically for a TV series.

_Members are identical to `MediaInfo`_

#### `EpisodeInfo` derived from `TvSeriesInfo`

An episode belonging to a tv series, much like `TvSeriesInfo`, but with a season and episode number.

| Member | Type | Description |
| :---: | :---: | :--- |
| `episode` | `int` | The episode number for this episode |
| `season` | `int` | The season number for this episode |

##### `.from_tv_series(tv_series, season, episode)`

This `classmethod` provides the ability to create an `EpisodeInfo` from an existing `TvSeriesInfo`. This can be used when the API returns a `TvSeriesInfo` and you would like to use a method that requires a `EpisodeInfo` instead such as `AuthSubWinder`'s `search_subtitles` method. This information could be entered manually or found using something like a regex on the filename.

```python
# Let's assume we know we want to search for subtitles for the S01E02 of
# `tv_series`
episode = EpisodeInfo.from_tv_series(tv_series, 1, 2)
```

#### `SubtitlesInfo`

| Member | Type | Description |
| :---: | :---: | :--- |
| `downloads` | `int` | The number of times these subtitles were downloaded |
| `encoding` | `str` | The text encoding type of the subtitles file |
| `ext` | `str` | The extension of the subtitles file |
| `file_id` | `str` | The unique id for the subtitles file (not sure why this is separate from `id` |
| `filename` | `str` | The uploaded filename given for the subtitles |
| `id` | `str` | The unique id for the subtitles |
| `lang_2` | `str` | The subtitles' language in the 2 letter format |
| `lang_3` | `str` | The subtitles' language in the 3 letter format |
| `num_comments` | `int` | The number of comments left on the subtitles |
| `rating` | `float` | If no ratings are left then `rating` is `None` otherwise its the average rating left on the subtitles |
| `size` | `int` | The size of the subtitles file in bytes |

### `subwinder.media` module

This module just contains the `Subtitles` and `Media` classes used to create objects from local files.

### `subwinder.results` module

This module just contains the `SearchResult` class and should likely just be merged into `subwinder.info`