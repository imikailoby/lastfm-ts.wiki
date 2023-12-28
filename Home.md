# Foreword

> [!NOTE]
> The client works with the **Last.fm API 2.0** [https://ws.audioscrobbler.com/2.0](https://ws.audioscrobbler.com/2.0)

This documentation contains the list of the available methods, as well as some insights into specific feature implementations, highlighting discrepancies between the Last.fm API's documented and actual behaviors.

Before starting, read the [official Last.fm API documentation](https://www.last.fm/api). It may also be useful to check the [official support forum](https://support.last.fm/c/support/api/47) for questions and issues regarding the API.

# Getting Started

1. Install the package via the preferred package manager.
1. Obtain the **Last.fm API Key** ([Read more](https://www.last.fm/api#getting-started)).
2. Initialize the `LastFm` class with the obtained API key.

Example:

```ts
import { LastFm } from '@imikailoby/lastfm-ts’;

const lastFm = new LastFm('api_key'); // Insert your API key

lastFm.user.getInfo({ user: 'imikailoby' }).then((response) => {
    const { user } = response;
    // Do something with user data
});
```

# Available Methods

> [!NOTE]
> In the next sections, the `lastFm` name will be used as a reference for the initialized class.

This client accommodates varying response structures from different API methods by utilizing generic types. Check the examples to see how to get the correct data type for the specific responses.

## album

### `album.getInfo()`

Get the metadata and tracklist for an album on Last.fm using the album and artist names.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|album|`string`|**required**|The album name.|
|username|`string`|-|The username for the context of the request. If supplied, the user's playcount for this album is included in the response.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|
|lang|`string`|-|The language to return the biography in, expressed as an [ISO 639 alpha-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes) code.|

```ts
const response = await lastFm.album.getInfo({
    artist: 'Three Days Grace',
    album: 'One-X',
});

const responseWithUserPlaycount = await lastFm.album.getInfo<'userplaycount'>({
    artist: 'Three Days Grace',
    album: 'One-X',
    username: 'imikailoby',
});
```

### `album.getTags()`

Get the tags applied by an individual user to an album on Last.fm.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|album|`string`|**required**|The album name.|
|user|`string`|**required**|The username.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|

```ts
const response = await lastFm.album.getTags({
    artist: 'Three Days Grace',
    album: 'One-X',
    user: 'imikailoby',
});
```

### `album.getTopTags()`

Get the top tags for an album on Last.fm, ordered by popularity.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|album|`string`|**required**|The album name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|

```ts
const response = await lastFm.album.getTopTags({
    artist: 'Three Days Grace',
    album: 'One-X',
});
```

### `album.search()`

Search for an album by name. Returns album matches sorted by relevance.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|album|`string`|**required**|The album name.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.album.search({
    album: 'One-X',
});
```