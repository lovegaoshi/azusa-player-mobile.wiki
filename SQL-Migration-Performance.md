JSON (old): playlist is stored as a giant JSON.stringify into a SQLite backed key-value store. Specifically playlist.songList is chucked into 400 item arrays and stored into separate key-value pairs. the suspicion is this item array is quite slow with no data to back this claim up.
SQL (new): playlist is stored as a much smaller JSON.stringify, playlist.songList is a list of song indices where is hydrated via an inner join statement.

| Operation | JSON (ms) | SQL (ms) |
| - | - | - | 
|hydrate 5k song playlist (daily operation/goToPlaylist)| | | 
|restore player data, ~50k song total (NoxSync)|||
|migrate JSON to SQL, restore player data, ~50k song total (APMMigration)|||