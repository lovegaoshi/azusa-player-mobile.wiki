JSON (old): playlist is stored as a JSON.stringify into a SQLite backed key-value store. Specifically playlist.songList is chucked into 400 item arrays and stored into separate key-value pairs. songList is hydrated via multiple JSON.parse and then array.concat. the suspicion is this hydration is quite slow due to JSON.parsing a very large string with no data to back this claim up.

SQL (new): playlist is stored as a slightly larger JSON.stringify, playlist.songList is a list of song indices where is hydrated via an inner join statement.

| Operation | JSON (ms) | SQL, emulator (ms) | SQL, S21 (ms)| 
| - | - | - | - |
|hydrate 5k song playlist (daily operation/goToPlaylist)| | |  |
|restore player data, ~50k song total (NoxSync)||||


APMMigration performance:
|device|playlist length|time (ms)|ms/song|
|------|---------------|---------|--------|
|emulator|4530 |73138|16.1452538631347|
|emulator|271 |3956|14.5977859778598|
|emulator|5895 |90014|15.269550466497|
|emulator|179 |2389|13.3463687150838|
|emulator|63 |961|15.2539682539683|
|emulator|373 |5649|15.1447721179625|
|emulator|152 |1740|11.4473684210526|
|emulator|1927 |28566|14.8240788790867|
|emulator|5548 |87016|15.6842105263158|
|emulator|723 |11783|16.2973720608575|
|emulator|39 |551|14.1282051282051|
|emulator|70 |944|13.4857142857143|
|emulator|116 |1660|14.3103448275862|
|emulator|3319 |51894|15.6354323591443|
|emulator|17695 |288131|16.2831873410568|
|emulator|131 |2716|20.7328244274809|
|emulator|108 |1744|16.1481481481482|
|emulator|731 |11611|15.8837209302326|
|emulator|251 |3869|15.4143426294821|
|emulator|66 |992|15.030303030303|
|emulator|245 |4283|17.4816326530612|
|emulator|9 |149|16.5555555555556|
|emulator|10465 |167373|15.9935977066412|
|emulator|2968 |46271|15.5899595687332|
|emulator|4943 |78597|15.9006676107627|
|emulator|131 |2128|16.2442748091603|
|emulator|4059 |62176|15.3180586351318|


statistics
|device|count|time (s)|ms/song|
|------|-----|--------|-------|
|emulator|65007|1030.301|15.48691478|