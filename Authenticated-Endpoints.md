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
* `name_format`: (default `"{upload_filename}"`) is the format used to name the downloaded subtitles. It defaults to the uploaded filename for the subtitles: however, it gets `format`ed with possible values including `media_name` for the name of the `Media` without the file extension originally searched for (same situation as `download_dir`, may have to set `.media.filename`), `lang_2`, `lang_3`, `ext`, `upload_name`, and `upload_filename`. A popular format would be `"{media_name}.{lang_3}.{ext}"`.
* Returns the filepaths of where subtitles were downloaded.

```python
# If the `dirname is None` then we can avoid an exception by either setting the
# `dirname` or specifying the `download_dir` for `download_subtitles`
assert downloads[0].media.dirname is None
downloads[0].media.dirname = "/path/to/subtitles"
download_paths = asw.download_subtitles(
    downloads, name_format="{upload_name}-{lang_2}.{ext}"
)
```

#### `.get_comments(search_results)`

Get comments will get any of the comments people left on all the `search_results`.

* `search_results` is a list of `SearchResults` to get comments for.
* Returns a list of lists of `Comment`s where each list is all the comments left on each `SearchResult`.

```python
# Say we wanted to print out any of the comments left on the `search_results`
result_comments = asw.get_comments(search_results)
for result, comments in zip(search_results, result_comments):
    print(f"{result.media.name} Comments:")
    for comment in comments:
        print(f"{comment.author.nickname}: {comment.comment_str}")
```

#### `.guess_media(queries, ranking_func, **rank_params)`

Tries to guess the movies or TV series that match the each of the `queries` strings.

* `queries` is a list of strings to guess media for.
* `ranking_func` (default `subwinder.ranking._rank_guess_media`) is a function used to pick the "best" media from the returned guesses. This function takes each returned response that is formatted [as specified here](https://trac.opensubtitles.org/projects/opensubtitles/wiki/XMLRPC#GuessMovieFromString) along with any `**rank_params` provided, and returns the values considered the best match. The default ranking function doesn't take any extra values, and just returns the one listed as the `"BestGuess"`, but you can provide a custom function to use instead as long as it takes and returns values in the provided way.
* `**rank_params` (default `{}`) Any extra params to get passed to `ranking_func`.
* Returns a list of either `MovieInfo` or `TvSeriesInfo` objects matching the guess for each string in `queries`.

```python
def custom_guess_media_ranking(results, query, guess_key="BestGuess"):
    return results[guess_key]


guesses = asw.get_comments(
    queries=["matrix reloaded", "aliens", "jojo rabbit"],
    ranking_func=custom_guess_media_ranking,
    guess_key="GuessMovieFromString",
)
```

#### `.ping()`

The API automatically logs users out after 15 minutes of no activity, so if you want to keep a session active, but have no work to do currently you can call this method every 15 minutes (or just start a new session later).

```python
# Just keeps the session active
asw.ping()
```

#### `.report_movie(search_result)`

**Note:** this can only be used for `SearchResult`s that were found by searching with a `Media` object since it's tied to that specific file.

This is used to hint to the API that the subtitles for this `SearchResult` are wrong for this specific `Media`. They could be de-synchronized, list the wrong language, etc.. After some number of reports the hash will be removed from the database.

* `search_result` is a `SearchResult` object.

```python
asw.report_movie(search_result)
```

#### `.search_subtitles(queries, ranking_func, **rank_params)`

Searches for subtitles for each query in `queries`. The API also limits the number of `queries` allowed, but again this library automatically batches the requests for you.

* `queries` is a list of either `Media`, `MovieInfo`, or `EpisodeInfo` objects that you would like to search for subtitles with.
* `ranking_func` (default `subwinder.ranking._rank_search_subtitles`) is the function used to try to pick the best match for the query from the results. This function takes the `results` returned by the API along with the matching `query` and any `**rank_params` passed in and returns the best result matching the query. A custom function can be specified as well as long as it matches the same interface.
* `**rank_params` (default `{"exclude_bad:" True, "sub_exts": None}`) are passed to the `ranking_func` by default the ranking function picks the result with the highest `"Score"`. If `exclude_bad` is `True` then it will skip any subtitles that are listed as bad. `sub_exts` can be used to pass a list of excepted formats such as `["srt", "ssa"]`.
* Returns a list of either `SearchResult` or `None` for each of the `queries`.

```python
def custom_search_subtitles_ranking(results, query, index=0):
    # Just return the result at `index` if it exists
    return results[index] if len(results) > index else None


search_results = asw.search_subtitles(
    queries, ranking_func=custom_search_subtitles_ranking, index=3
)
```

#### `.suggest_media(query)`

Much like `guess_media` this attempts to guess the media for `query`. I'm honestly not sure how much it's use-case differs from that of `guess_media` other than only taking one query.

* `query` is a string that you would like to search for.
* Returns a list of either `MovieInfo` or `TvSeriesInfo` objects attempting to match the `query`.

```python
media_results = asw.suggest_media("matrix")
```

#### `.user_info()`

Used to get info on the signed in user, it returns all the information provided in the `FullUserInfo` class.

* Returns the `FullUserInfo` object for the signed in user.

```python
user_info = asw.user_info()
````