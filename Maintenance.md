## DB
APM uses expo/sqlite; noxplayer uses postgresql/pglite/indexeddb. postgresql and sqlite's schema generation are NOT the same. 

make sure to run npx drizzle-kit generate afterwards