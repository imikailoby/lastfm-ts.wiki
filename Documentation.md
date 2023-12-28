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

> [!NOTE]
> In the next sections, the `lastFm` name will be used as a reference for the initialized class.