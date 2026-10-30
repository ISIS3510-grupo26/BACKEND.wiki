#	Change	Why	Responsible	App
1	The taste profile and the favorites are now saved on the phone with DataStore	Before they lived in Compose state and in the ViewModel, so closing the app erased what the student had chosen	Lucas Galindo	Kotlin
2	The hourly popularity cache (BQ11) went from a HashMap to an LruCache	The HashMap never released anything: every hour the app stayed open left an expired entry in memory	Lucas Galindo	Kotlin
3	Fixed the favorite heart and the reviews that disappeared from the restaurant page	Both were bugs found after Sprint 2	Tomas Diaz	Kotlin


## 2. Eventual connectivity scenarios

**BQ 14**

| # | Scenario | How the app behaves | Strategy | Responsible |
|---|---|---|---|---|
| 1 | The student opens the Taste Map without internet, after having used it before | The map shows the last saved picks with the banner "Offline · showing your last picks from HH:mm". Pins and the place card work, and map areas seen before still load | Local fallback: SQLite + preferences, cached map tiles | Esteban Alvarado |
| 2 | The student opens the Taste Map without internet for the first time | A clear message explains there is no saved data yet, with a Retry button | Graceful degradation | Esteban Alvarado |
| 3 | The connection comes back while the student is on the map | The map reloads by itself; the student doesn't need to press anything | Connectivity stream with automatic retry | Esteban Alvarado |
| 4 | The student taps a pin and opens the place without internet | The Place Detail shows the last saved version with "Offline · saved on HH:mm". Writing a review is disabled with "Reviews need internet" | Local fallback: SQLite | Esteban Alvarado |
| 5 | The map records BQ14 events while offline, and the app is closed | Events are saved in a local file and sent as soon as the connection returns, even after restarting the app | Store and forward: local file outbox | Esteban Alvarado |

**Rationale:** Students use the map while walking around campus, where the signal comes and goes. Instead of a generic error screen, each view keeps working with the last data it saw, tells the student how old that data is, and updates by itself when the connection returns. Writing a review is the only action blocked offline, because a review shown as published but not saved would mislead the student.

## 3a. Features delivered

**BQ 14**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Live Taste Map with the nearest highest rated places the student hasn't tried, BQ3 (Sprint 2) | Esteban Alvarado | Flutter + Backend |
| 2 | Service Adapter for the recommendations endpoint, Sprint 2 correction | Esteban Alvarado | Flutter |
| 3 | Unicode-safe passwords: emojis, accents and no 72 byte bcrypt limit, Sprint 2 auth correction | Esteban Alvarado | Flutter + Backend |
| 4 | Offline Taste Map and Place Detail with automatic reconnection | Esteban Alvarado | Flutter |
| 5 | BQ14 map display issues report | Esteban Alvarado | Backend + Flutter |
| 6 | Team dashboard with every dashboard BQ in one page | Esteban Alvarado | Backend |

## 3b. Business questions

**BQ 14**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 14 | Esteban Alvarado | Type * | The Taste Map depends on GPS, the network and an external map service, so it can fail in ways the team never sees. BQ14 counts every map load, how many showed places wrong or not at all, and why, and recommends whether the map must be improved. It is shown in the team dashboard. |

## 3c. Eventual connectivity strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Local fallback with saved data | Taste Map and Place Detail, `taste_map_loader.dart`, `place_detail_screen.dart` | The two views keep working offline with the last data they saw instead of a generic error. | Esteban Alvarado |
| Automatic retry on reconnection | Connectivity stream in both screens | The student gets fresh data as soon as the signal returns, without pressing Retry. | Esteban Alvarado |
| Store and forward | `map_event_outbox.dart` | BQ14 events created offline are not lost, even if the app is closed. | Esteban Alvarado |

## 3d. Local storage strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, sqflite | `local_database.dart`: tables `taste_map_picks` and `spot_details` | Picks and place details are structured records that are read and replaced as a whole; a table per entity keeps them consistent with one transaction. | Esteban Alvarado |
| Preferences, shared_preferences | `TasteMapPrefs`: last sync time and position | Small key-value metadata that doesn't need a table. | Esteban Alvarado |
| Local file | `map_events.json` in the app documents directory | A simple append-only list of pending events that is read once and deleted. | Esteban Alvarado |

## 3e. Multi-threading strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Isolate | `Isolate.run` in `recommendations_service_adapter.dart` | JSON parsing runs off the UI thread, so the map never freezes. | Esteban Alvarado |
| Future with handler | Saves to SQLite, preferences and the outbox with `.then()` and `.catchError()` | Disk writes are fire-and-forget; the UI never waits for them and a failed write doesn't break the screen. | Esteban Alvarado |
| async/await | `TasteMapLoader.load()` | The loading steps read in order: location, cache, network, storage. | Esteban Alvarado |
| Stream | `Connectivity().onConnectivityChanged` in the Taste Map and Place Detail | The screens react the moment the connection changes. | Esteban Alvarado |

## 3f. Caching strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache | `lru_cache.dart`, used by `TasteMapLoader` | Built on a LinkedHashMap for O(1) reads, writes and eviction. Capacity 8 positions rounded to about 110 m, TTL 5 minutes: a student moves between a few campus spots and ratings don't change that fast. Avoids repeating the same request. | Esteban Alvarado |
| Image cache library | `cached_tile_provider.dart` with `cached_network_image` | Map tiles are saved on disk, so known areas load offline and the app makes fewer requests to OpenStreetMap. | Esteban Alvarado |

## Contributions

### Esteban Alvarado

- Implement Service Adapter for the Taste Map (recommendations_service_adapter.dart) in Flutter app — front-flutter #12
- Implement LRU cache, cached map tiles, isolate parsing and futures with handlers (lru_cache.dart, cached_tile_provider.dart) in Flutter app — front-flutter #11
- Implement offline Taste Map and Place Detail with SQLite, preferences and automatic reconnection (local_database.dart, taste_map_screen.dart, place_detail_screen.dart) in Flutter app — front-flutter #10
- Implement BQ14 map display events with local file outbox (map_event_outbox.dart, telemetry_event.dart) in Flutter app — front-flutter #9
- Implement BQ14 endpoint and team dashboard (analytics.py, analytics_service.py, dashboard.html) in Backend — BACKEND #30
- Fix password length and Unicode bugs in authentication (auth_service.py, schemas.py) in Backend — BACKEND #31
- Align password rules and messages with the backend (password_rules.dart, login_screen.dart) in Flutter app — front-flutter #13
- Pull requests: front-flutter #PR, #PR · BACKEND #PR, #PR
- Reviewed and approved PR #__ of __