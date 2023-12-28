# Foreword

> [!NOTE]
> The client works with the **Last.fm API 2.0** [https://ws.audioscrobbler.com/2.0](https://ws.audioscrobbler.com/2.0)

This documentation contains the list of the available methods, as well as some insights into specific feature implementations, highlighting discrepancies between the Last.fm API's documented and actual behaviors.

Before starting, read the [official Last.fm API documentation](https://www.last.fm/api). It may also be useful to check the [official support forum](https://support.last.fm/c/support/api/47) for questions and issues regarding the API.

> [!IMPORTANT]
> Please check the [FAQ](https://github.com/imikailoby/lastfm-ts/wiki#faq) section as well.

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

## artist

### `artist.getCorrection()`

Use the Last.fm corrections data to check whether the supplied artist has a correction to a canonical artist.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|

```ts
const response = await lastFm.artist.getCorrection({
    artist: 'Guns and Roses',
});
```

### `artist.getInfo()`

Get the metadata for an artist (biography included).

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|username|`string`|-|The username for the context of the request. If supplied, the user's playcount for this artist is included in the response.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|
|lang|`string`|-|The language to return the biography in, expressed as an [ISO 639 alpha-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes) code.|

```ts
const response = await lastFm.artist.getInfo({
    artist: 'Guns and Roses',
});

const responseWithUserPlaycount = await lastFm.artist.getInfo<'userplaycount'>({
    artist: 'Guns and Roses',
    username: 'imikailoby',
});
```

### `artist.getSimilar()`

Get all the artists similar to this artist.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|limit|`string`|-|Limit the number of similar artists returned.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|

```ts
const response = await lastFm.artist.getSimilar({
    artist: 'Guns and Roses',
});
```

### `artist.getTags()`

Get the tags applied by an individual user to an artist on Last.fm.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|user|`string`|**required**|The username.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|

```ts
const response = await lastFm.artist.getTags({
    artist: 'Guns and Roses',
    user: 'imikailoby',
});
```

### `artist.getTopAlbums()`

Get the top albums for an artist on Last.fm, ordered by popularity.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.artist.getTopAlbums({
    artist: 'Guns and Roses',
});
```

### `artist.getTopTags()`

Get the top tags for an artist on Last.fm, ordered by popularity.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|

```ts
const response = await lastFm.artist.getTopTags({
    artist: 'Guns and Roses',
});
```

### `artist.getTopTracks()`

Get the top tracks by an artist on Last.fm, ordered by popularity.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist names into correct artist names, returning the correct version in the response instead.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.artist.getTopTracks({
    artist: 'Guns and Roses',
});
```

### `artist.search()`

Search for an artist by name. Returns artist matches sorted by relevance.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.artist.search({
    artist: 'Guns and Roses',
});
```

## chart

### `chart.getTopArtists()`

Get the top artists chart.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.chart.getTopArtists();
```

### `chart.getTopTags()`

Get the top tags chart.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.chart.getTopTags();
```

### `chart.getTopTracks()`

Get the top tracks chart.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.chart.getTopTracks();
```

## geo

### `geo.getTopArtists()`

Get the most popular artists on Last.fm by country.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|country|`string`|**required**|A country name, as defined by the [ISO 3166-1](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) country names standard.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.geo.getTopArtists({
    country: 'Lithuania',
});
```

### `geo.getTopTracks()`

Get the most popular tracks on Last.fm last week by country.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|country|`string`|**required**|A country name, as defined by the [ISO 3166-1](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) country names standard.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.geo.getTopTracks({
    country: 'Lithuania',
});
```

## library

### `library.getArtists()`

A paginated list of all the artists in a user's library, with play counts and tag counts.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.library.getArtists({
    user: 'imikailoby',
});
```

## tag

### `tag.getInfo()`

Get the metadata for a tag.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|tag|`string`|**required**|The tag name.|
|lang|`string`|-|The language to return the wiki in, expressed as an [ISO 639 alpha-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes) code.|

```ts
const response = await lastFm.tag.getInfo({
    tag: 'rock',
});
```

### `tag.getTopAlbums()`

Get the top albums tagged by this tag, ordered by tag count.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|tag|`string`|**required**|The tag name.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.tag.getTopAlbums({
    tag: 'rock',
});
```

### `tag.getTopArtists()`

Get the top artists tagged by this tag, ordered by tag count.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|tag|`string`|**required**|The tag name.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.tag.getTopArtists({
    tag: 'rock',
});
```

### `tag.getTopTags()`

Fetches the top global tags on Last.fm, sorted by popularity (number of times used).

```ts
const response = await lastFm.tag.getTopTags();
```

### `tag.getTopTracks()`

Get the top tracks tagged by this tag, ordered by tag count.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|tag|`string`|**required**|The tag name.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.tag.getTopTracks({
    tag: 'rock',
});
```

## track

### `track.getCorrection()`

Use the Last.fm corrections data to check whether the supplied track has a correction to a canonical track.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|track|`string`|**required**|The track name.|

```ts
const response = await lastFm.track.getCorrection({
    artist: 'Linkin Park',
    track: 'Numb',
});
```

### `track.getInfo()`

Get the metadata for a track on Last.fm using the artist/track name.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|track|`string`|**required**|The track name.|
|username|`string`|-|The username for the context of the request. If supplied, the user's playcount for this track and whether they have loved the track is included in the response.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist and track names into correct artist and track names, returning the correct version in the response instead.|

```ts
const response = await lastFm.track.getInfo({
    artist: 'Linkin Park',
    track: 'Numb',
});

const responseWithUserPlaycount = await lastFm.track.getInfo<'userplaycount'>({
    artist: 'Linkin Park',
    track: 'Numb',
    username: 'imikailoby',
});
```

### `track.getSimilar()`

Get the similar tracks for this track on Last.fm, based on listening data.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|track|`string`|**required**|The track name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist and track names into correct artist and track names, returning the correct version in the response instead.|
|limit|`string`|-|Maximum number of similar tracks to return.|

```ts
const response = await lastFm.track.getSimilar({
    artist: 'Linkin Park',
    track: 'Numb',
});
```

### `track.getTags()`

Get the tags applied by an individual user to a track on Last.fm.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|track|`string`|**required**|The track name.|
|user|`string`|**required**|The username.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist and track names into correct artist and track names, returning the correct version in the response instead.|

```ts
const response = await lastFm.track.getTags({
    artist: 'Linkin Park',
    track: 'Numb',
    user: 'imikailoby',
});
```

### `track.getTopTags()`

Get the top tags for this track on Last.fm, ordered by tag count.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|artist|`string`|**required**|The artist name.|
|track|`string`|**required**|The track name.|
|autocorrect|`'0' \| '1'`|-|Transform misspelled artist and track names into correct artist and track names, returning the correct version in the response instead.|

```ts
const response = await lastFm.track.getTopTags({
    artist: 'Linkin Park',
    track: 'Numb',
});
```

### `track.search()`

Search for a track by track name. Returns track matches sorted by relevance.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|track|`string`|**required**|The track name.|
|artist|`string`|-|Narrow your search by specifying an artist.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.track.search({
    track: 'Numb',
});
```

## user

### `user.getFriends()`

Get a list of the user's friends on Last.fm.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getFriends({
    user: 'imikailoby',
});
```

### `user.getInfo()`

Get information about a user profile.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|

```ts
const response = await lastFm.user.getInfo({
    user: 'imikailoby',
});
```

### `user.getLovedTracks()`

Get the last tracks loved by a user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getLovedTracks({
    user: 'imikailoby',
});
```

### `user.getPersonalTags()`

Get the user's personal tags.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|tag|`string`|**required**|The tag you're interested in.|
|taggingtype|`'artist' \| 'album' \| 'track'`|**required**|The type of items which have been tagged.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const responseWithArtists = await lastFm.user.getPersonalTags<'artist'>({
    user: 'imikailoby',
    tag: 'rock',
    taggingtype: 'artist',
});

const responseWithAlbums = await lastFm.user.getPersonalTags<'album'>({
    user: 'imikailoby',
    tag: 'rock',
    taggingtype: 'album',
});

const responseWithTracks = await lastFm.user.getPersonalTags<'track'>({
    user: 'imikailoby',
    tag: 'rock',
    taggingtype: 'track',
});
```

### `user.getRecentTracks()`

Get a list of the recent tracks listened to by this user. Also includes the currently playing track with the nowplaying="true" attribute if the user is currently listening.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|extended|`'0' \| '1'`|-|Includes extended data in each artist, and whether or not the user has loved each track|
|from|`string`|-|Beginning timestamp of a range - only display scrobbles after this time, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|
|to|`string`|-|End timestamp of a range - only display scrobbles before this time, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getRecentTracks({
    user: 'imikailoby',
});

const responseExtended = await lastFm.user.getRecentTracks<'extended'>({
    user: 'imikailoby',
    extended: '1',
});
```

### `user.getTopAlbums()`

Get the top albums listened to by a user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|period|`'overall' \| '7day' \| '1month' \| '3month' \| '6month' \| '12month'`|-|The time period over which to retrieve top albums for.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getTopAlbums({
    user: 'imikailoby',
});
```

### `user.getTopArtists()`

Get the top artists listened to by a user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|period|`'overall' \| '7day' \| '1month' \| '3month' \| '6month' \| '12month'`|-|The time period over which to retrieve top artists for.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getTopArtists({
    user: 'imikailoby',
});
```

### `user.getTopTags()`

Get the top tags used by this user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|limit|`string`|-|The number of results to fetch per page.|

```ts
const response = await lastFm.user.getTopTags({
    user: 'imikailoby',
});
```

### `user.getTopTracks()`

Get the top artists listened to by a user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|period|`'overall' \| '7day' \| '1month' \| '3month' \| '6month' \| '12month'`|-|The time period over which to retrieve top tracks for.|
|limit|`string`|-|The number of results to fetch per page.|
|page|`string`|-|The page number to fetch.|

```ts
const response = await lastFm.user.getTopTracks({
    user: 'imikailoby',
});
```

### `user.getWeeklyAlbumChart()`

Get an album chart for a user profile, for a given date range. If no date range is supplied, it will return the most recent album chart for this user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|from|`string`|-|The date at which the chart should start from, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|
|to|`string`|-|The date at which the chart should end on, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|

```ts
const response = await lastFm.user.getWeeklyAlbumChart({
    user: 'imikailoby',
});
```

### `user.getWeeklyArtistChart()`

Get an artist chart for a user profile, for a given date range. If no date range is supplied, it will return the most recent artist chart for this user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|from|`string`|-|The date at which the chart should start from, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|
|to|`string`|-|The date at which the chart should end on, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|

```ts
const response = await lastFm.user.getWeeklyArtistChart({
    user: 'imikailoby',
});
```

### `user.getWeeklyTrackChart()`

Get a track chart for a user profile, for a given date range. If no date range is supplied, it will return the most recent track chart for this user.

|Params|Type|Required|Info|
|---|:---:|:---:|---|
|user|`string`|**required**|The username.|
|from|`string`|-|The date at which the chart should start from, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|
|to|`string`|-|The date at which the chart should end on, in [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) format. This must be in the [UTC timezone](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).|

```ts
const response = await lastFm.user.getWeeklyTrackChart({
    user: 'imikailoby',
});
```

# API Error codes
|Enum|Code|Info|
|---|:---:|---|
|`ApiError.INVALID_SERVICE`|2|This service does not exist.|
|`ApiError.INVALID_METHOD`|3|No method with that name in this package.|
|`ApiError.AUTHENTICATION_FAILED`|4|You do not have permissions to access the service.|
|`ApiError.INVALID_FORMAT`|5|This service doesn't exist in that format.|
|`ApiError.INVALID_PARAMETERS`|6|Your request is missing a required parameter.|
|`ApiError.INVALID_RESOURCE`|7|Invalid resource specified.|
|`ApiError.OPERATION_FAILED`|8|Something else went wrong.|
|`ApiError.INVALID_SESSION_KEY`|9|Please re-authenticate.|
|`ApiError.INVALID_API_KEY`|10|You must be granted a valid key by Last.fm.|
|`ApiError.SERVICE_OFFLINE`|11|This service is temporarily offline. Try again later.|
|`ApiError.INVALID_METHOD_SIGNATURE_SUPPLIED`|13|Invalid method signature supplied.|
|`ApiError.TEMPORARY_ERROR`|16|There was a temporary error processing your request. Please try again.|
|`ApiError.SUSPENDED_API_KEY`|26|Access for your account has been suspended, please contact Last.fm.|
|`ApiError.RATE_LIMIT_EXCEEDED`|29|Your IP has made too many requests in a short period.|


# FAQ

**Q: Why does the `user.getFriends()` not include the `recenttracks` parameter, despite its presence in the documentation?**

A: Looks like the param has been removed for performance reasons and documentation hasn't been updated yet ([More info](https://support.last.fm/t/friends-recent-listening-is-not-returned-with-user-getfriends-method/5825)).

***

**Q: Why is the `streamable` attribute not included in the interfaces if the API returns it for some objects?**

A: This attribute is deprecated and will be removed at some point ([More info](https://support.last.fm/t/is-the-streamable-attribute-broken-it-always-returns-0/39723)).

***

**Q: Why doesn't the `user` have the `getWeeklyChartList()` method, even though it's documented as a public method?**

A: Looks like the method is dead ([More info](https://support.last.fm/t/user-getweeklychartlist-doesnt-return-the-latest-charts/7333)).

***

**Q: Why does the `geo.getTopTracks()` not include the `location` parameter, despite its presence in the documentation?**

A: Looks like it's no longer supported ([More info](https://support.last.fm/t/geo-gettoptracks-list-for-an-optional-location-metro/7446)).

***

**Q: Why doesn't the `tag` have the `getSimilar()` method, even though it's documented as a public method?**

A: Looks like the method is dead ([More info](https://support.last.fm/t/tag-getsimilar-returns-nothing/7188)).

***

**Q: Why doesn't the `tag` have the `getWeeklyChartList()` method, even though it's documented as a public method?**

A: Looks like the method is dead ([More info](https://support.last.fm/t/how-to-get-a-chart-from-a-tag-getweeklychartlist-result/43594)).

***

**Q: Why do all methods that could potentially allow specifying an `mbid` instead of other required attributes (such as `artist` and `album` in `album.getTopTags()`) lack the `mbid` parameter?**

A: Getting data by `mbid` is broken and has not been fixed yet ([More info](https://support.last.fm/t/track-gettoptags-by-mbid/2703)).