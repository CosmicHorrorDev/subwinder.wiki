## Authenticated Endpoints

All functionality with the authenticated API is exposed exclusively through the `subwinder.auth` module.

### `subwinder.auth` module

This contains solely the `AuthSubWinder` class with the following functionality.

```python
from subwinder.auth import AuthSubWinder
```

#### Initialization

`AuthSubWinder` is initialized using a `with` statement to handle automatically logging in and out of the API. This is done by providing the `username`, `password`, and `useragent` for your application. These can be passed in the constructor, or set using the `OPEN_SUBTITLES_USERNAME`, `OPEN_SUBTITLES_PASSWORD`, and `OPEN_SUBTITLES_USERAGENT` environment variables.

```python
with AuthSubWinder("<username>", "<password>", "<useragent>") as asw:
    ...
```

#### `.download_subtitles(downloads, download_dir, name_format)`

Download subtitles will download the subtitles for all the `downloads` either beside the original media or to `download_dir` using the naming scheme specified by `name_format`. The API limits requests to 20 downloads, but this library automatically batches the requests in groups of 20 for you.

* `downloads` is a list of `SearchResults` to download subtitles for.
* `download_dir` (default `None`) is the directory to download all subtitles to. When `None` it is the directory of each of the original `Media` searched for: however, if the search was done using some `MediaInfo` returned by another method then there is no directory info stored (one of the items in `downloads` would have `.media.dirname is None`). In this case you can set the `dirname` explicitly, or you can set `download_dir` to have all subtitles download there.
* `name_format`: (default `"{upload_filename}"`) is the format used to name the downloaded subtitles. It defaults to the uploaded filename for the subtitles: however, it gets `format`ed with possible values including `media_name` for the name of the `Media` without the file extension originally searched for (same situation as `download_dir`, may have to set `.media.filename`), `lang_2`, `lang_3`, `ext`, `upload_name`, and `upload_filename`. A popular format would be `"{media_name}.{lang_3}.{ext}"`

```python
# We can avoid an exception by either setting the `dirname` or specifying the
# `download_dir`
assert downloads[0].media.dirname is None
downloads[0].media.dirname = "/path/to/subtitles"
download_paths = asw.download_subtitles(
    downloads, name_format="{upload_name}-{lang_2}.{ext}"
)
```

#### `.get_comments(search_results)`

#### `.guess_media(queries, ranking_func, **rank_params)`

#### `.ping()`

#### `.report_movie(search_result)`

#### `.search_subtitles(queries, ranking_func, **rank_params)`

#### `.suggest_media(query)`

#### `.user_info()`
