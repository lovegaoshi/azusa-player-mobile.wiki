to load the next song, `RNTPUtils.songlistToTracklist` is used;

`RNTPUtils.songlistToTracklist` takes array of `NoxMedia.Song` and calls `RNTPUtils.resolveAndCache`;

`RNTPUtils.resolveAndCache` awaits `SongOperation.resolveUrl` and does caching functions from it;

`SongOperation.resolveUrl` ultimately returns `utils.mediafetch.resolveURL.fetchPlayUrlPromise`;

