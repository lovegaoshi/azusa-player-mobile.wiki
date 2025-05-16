JSON (old): playlist is stored as a JSON.stringify into a SQLite backed key-value store. Specifically playlist.songList is chucked into 400 item arrays and stored into separate key-value pairs. songList is hydrated via multiple JSON.parse and then array.concat. the suspicion is this hydration is quite slow due to JSON.parsing a very large string with no data to back this claim up.

SQL (new): playlist is stored as a slightly larger JSON.stringify, playlist.songList is a list of song indices where is hydrated via an inner join statement.

| Operation | JSON (ms) | SQL, emulator (ms) | SQL, S21 (ms)| 
| - | - | - | - |
|hydrate 5k song playlist (daily operation/goToPlaylist)| |3527|150|
|restore player data, ~50k song total (NoxSync)||||


APMMigration performance:

|device|count|time (s)|ms/song|
|------|-----|--------|-------|
|emulator|65007|1030.301|15.48691478|
|pixel 7|||