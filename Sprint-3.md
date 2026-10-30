## 1. Changes from Sprint 2

| # | Change | Why | Responsible | App |
|---|---|---|---|---|
| 1 | The taste profile and the favorites are now saved on the phone with DataStore | Before they lived in Compose state and in the ViewModel, so closing the app erased what the student had chosen | Lucas Galindo | Kotlin |
| 2 | The hourly popularity cache (BQ11) went from a HashMap to an LruCache | The HashMap never released anything: every hour the app stayed open left an expired entry in memory | Lucas Galindo | Kotlin |
| 3 | Fixed the favorite heart and the reviews that disappeared from the restaurant page | Both were bugs found after Sprint 2 | Tomas Diaz | Kotlin |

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

**BQ 6**

| # | Scenario | How the app behaves | Strategy | Responsible |
|---|---|---|---|---|
| 1 | The student opens For You without internet | "Best for you right now" still shows a ranking, built from the catalog and the wait times saved on the phone, with the label "Offline · using the wait times saved on this phone" | Network first with local fallback: Room | Lucas Galindo |
| 2 | The student writes a review without internet | The screen says "You're offline. Your review will be saved on this phone and posted when you reconnect." After publishing, the review shows up on the restaurant page as "Waiting to be posted" and is sent when the connection returns, even if the app was closed | Store and forward: Room queue + WorkManager | Lucas Galindo |
| 3 | The student writes a review without being signed in | The review is kept on the phone with "Sign in to post it" and goes out after the student signs in | Store and forward: Room queue | Lucas Galindo |
| 4 | The app is closed, runs out of battery or gets killed while the student is writing a review | When they come back, the stars and the text are still there ("Draft saved on this phone") | Local file draft | Lucas Galindo |
| 5 | The student opens "Popular by hour" without internet | The last saved ranking appears with "Offline · showing the last ranking saved X min ago. It refreshes when you reconnect." If nothing was ever saved, a message explains it and offers Retry | Last good response saved in a file | Lucas Galindo |
| 6 | The student edits their taste profile without internet | Everything works: "You're offline, and that's fine: your taste profile is saved on this phone and your matches are calculated here." | Offline first: DataStore, no network needed | Lucas Galindo |
| 7 | The student opens Saved without internet | Their favorites still show, with the banner "Offline: your saved places are shown from this phone." | Local data: DataStore | Lucas Galindo |

**Rationale:** Most of what BQ6 needs is already on the phone: the taste profile never leaves it and the wait times from BQ4 are stored in Room. So instead of hiding the section when there is no signal, the app calculates the same ranking with the data it has and says how old it is. Reviews were the riskiest part, because before this sprint a review written offline lived in memory and was lost when the app closed. Now publishing never depends on the network: the review goes into a queue and WorkManager sends it later.

**BQ 4**

| # | Scenario | How the app behaves | Strategy | Responsible |
|---|---|---|---|---|
| 1 | The student reports a wait time without internet | The card shows "Saved on your phone · will sync when you're online". The report is sent later with the time it was really made, and its `reportId` keeps the backend from counting it twice | Store and forward: Room queue + WorkManager | Tomas Diaz |
| 2 | The student opens the app without internet | The list shows the catalog saved on the phone with "Offline: showing the catalog saved X min ago. Tap to retry." On a first launch without any copy, the bundled catalog is used | Network first with local fallback: Room + bundled catalog | Tomas Diaz |
| 3 | The student opens a restaurant without internet | The page shows the last saved version with "Offline · showing info saved X min ago". If it was never opened before, it shows an error with Retry | Network first with local fallback: Room | Tomas Diaz |
| 4 | The student looks at "Picks near you" without internet | The last picks appear with "Offline · picks from X min ago". If there are none, "You're offline. Picks near you will load when you reconnect." | Last result saved in a file | Tomas Diaz |
| 5 | The student tries to sign in without internet | "You're offline. Signing in needs a connection; you can keep browsing meanwhile." The rest of the app keeps working | Graceful degradation | Tomas Diaz |
| 6 | The connection comes back | The app reloads the data and sends everything pending without the student pressing anything | Connectivity monitoring with automatic retry | Tomas Diaz |
| 7 | The student opens the Taste Map without internet | Pins come from the spots saved on the phone and open their saved info. Map areas seen before still load | Local fallback: Room + tile cache | Tomas Diaz |

**Rationale:** A wait time is only useful if it arrives, and the moment a student reports it is usually while standing in a line with bad signal. That's why reports are saved first and sent later, and why each one carries a `reportId`: if WorkManager retries, the backend ignores the copy. For reading, every screen tries the network first and falls back to the last copy it saved, so the app opens with data even underground or with mobile data 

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

**BQ 6**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Hourly ranking of restaurants by page views and searches, "Popular by hour", BQ11 (Sprint 2) | Lucas Galindo | Backend + Kotlin |
| 2 | BQ6 endpoint `/recommendations/best-for-you`: 50% wait time (last BQ4 report, if it's less than 2 hours old) and 50% match with the taste profile. Without a profile it ranks by wait time only | Lucas Galindo | Backend |
| 3 | `/spots` returns `latitude` and `longitude` for each restaurant | Lucas Galindo | Backend |
| 4 | BQ6 card in the team dashboard | Lucas Galindo | Backend |
| 5 | "Best for you right now" section. The match is calculated on the phone with the same formula as the backend, so the taste profile never leaves the device | Lucas Galindo | Kotlin |
| 6 | Reviews can be written and published offline, with an autosaved draft | Lucas Galindo | Kotlin |
| 7 | Taste profile and favorites saved on the phone, Sprint 2 correction | Lucas Galindo | Kotlin |
| 8 | "Popular by hour" and "Popular right now" work offline | Lucas Galindo | Kotlin |

**BQ 4**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Restaurant catalog and detail from the backend, with page-load telemetry for BQ1 and BQ2 (Sprint 2) | Tomas Diaz | Backend + Kotlin |
| 2 | BQ4 endpoints to report and read the last wait time of each restaurant, idempotent by `reportId`, with tests | Tomas Diaz | Backend |
| 3 | Wait time card on the restaurant page; a wait can be reported even offline | Tomas Diaz | Kotlin |
| 4 | "Picks near you": nearby places the student hasn't tried, using GPS (BQ3 in the Kotlin app) | Tomas Diaz | Kotlin |
| 5 | Sign in and sign up, with the session kept after closing the app | Tomas Diaz | Kotlin |
| 6 | Offline mode: local copy of the data and automatic sending of everything pending when the network returns | Tomas Diaz | Kotlin |
| 7 | Fixed the favorite heart and the disappearing reviews, Sprint 2 correction | Tomas Diaz | Kotlin |
| 8 | Taste Map showing the real Universidad de los Andes area (OpenStreetMap) with pins at the coordinates sent by the backend | Tomas Diaz | Kotlin |

## 3b. Business questions

**BQ 14**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 14 | Esteban Alvarado | Type * | The Taste Map depends on GPS, the network and an external map service, so it can fail in ways the team never sees. BQ14 counts every map load, how many showed places wrong or not at all, and why, and recommends whether the map must be improved. It is shown in the team dashboard. |

**BQ 6**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 6 | Lucas Galindo | Type 2 | Students have a short break between classes, so the best place is the one they like that won't make them wait 30 minutes. BQ6 mixes the last reported wait (BQ4) with how well each place matches the student's taste profile. The match is calculated on the phone because preferences like vegan or halal can reveal personal beliefs, so the backend only sends wait times. |

**BQ 4**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 4 | Tomas Diaz | Type 2 | The length of the line decides where a student eats more often than the menu does. BQ4 shows the last wait time reported by other students for each restaurant, so they know before walking there. It's also the data BQ6 needs to rank places by wait. |

## 3c. Eventual connectivity strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Local fallback with saved data | Taste Map and Place Detail, `taste_map_loader.dart`, `place_detail_screen.dart` | The two views keep working offline with the last data they saw instead of a generic error. | Esteban Alvarado |
| Automatic retry on reconnection | Connectivity stream in both screens | The student gets fresh data as soon as the signal returns, without pressing Retry. | Esteban Alvarado |
| Store and forward | `map_event_outbox.dart` | BQ14 events created offline are not lost, even if the app is closed. | Esteban Alvarado |

**BQ 6**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Network first with local fallback | `MejorParaTiRepository.kt` | If the backend doesn't answer, the ranking is built from the catalog and the wait times in Room. If the system already reports no network, the request is skipped instead of waiting for a timeout. | Lucas Galindo |
| Store and forward with WorkManager | `ResenasRepository.kt`, `ResenasPendientes.kt`, `EnvioPendientes.kt` | Publishing a review never depends on the network. WorkManager sends the queue even with the app closed, reading the token from DataStore because there is no ViewModel at that point. | Lucas Galindo |
| Local draft | `BorradorResena.kt` | The student doesn't lose a half-written review if the app dies. | Lucas Galindo |
| Last good response | `PopularidadRepository.kt` | "Popular by hour" shows the last ranking with its age instead of an error. | Lucas Galindo |
| Offline first | `AlmacenGusto.kt` | The taste profile and favorites never need the network, so those screens work the same with or without signal. | Lucas Galindo |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Network first with local fallback | `SpotsRepository.kt` | Catalog and detail always try the network and save every good answer in Room; without network they show that copy, or the bundled catalog on a first launch. | Tomas Diaz |
| Store and forward with WorkManager | `TiemposEsperaRepository.kt`, `EnvioPendientes.kt`, `SyncWorker.kt` | Wait reports and telemetry created offline aren't lost. The `reportId` makes retries safe. | Tomas Diaz |
| Connectivity monitoring with automatic retry | `EstadoRed.kt` | The app reloads and sends pending data as soon as the network comes back. | Tomas Diaz |
| Last result saved | `RecomendacionesRepository.kt` | "Picks near you" shows the last picks with their age. | Tomas Diaz |
| Graceful degradation | Sign in and "Picks near you" | Actions that really need the network say so clearly and the rest of the app keeps working. | Tomas Diaz |

## 3d. Local storage strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, sqflite | `local_database.dart`: tables `taste_map_picks` and `spot_details` | Picks and place details are structured records that are read and replaced as a whole; a table per entity keeps them consistent with one transaction. | Esteban Alvarado |
| Preferences, shared_preferences | `TasteMapPrefs`: last sync time and position | Small key-value metadata that doesn't need a table. | Esteban Alvarado |
| Local file | `map_events.json` in the app documents directory | A simple append-only list of pending events that is read once and deleted. | Esteban Alvarado |

**BQ 6**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, Room | Table `resenas_pendientes` in `ResenasPendientes.kt`; `CampusDb.kt` goes to version 2 with an explicit migration | Pending reviews are records that are sent oldest first and deleted one by one. Room returns them as a Flow, so a review shows up on the restaurant page as soon as it's published. The explicit migration keeps the events and wait reports a user had pending when updating the app; a destructive one would erase them. | Lucas Galindo |
| Preferences, DataStore | `AlmacenGusto.kt` (`"gusto"`): taste profile and favorites | A few loose values (texts and sets of texts) that are read all together when the app opens. A table would be too much. | Lucas Galindo |
| Local file | `borradores_resena/`, one JSON per restaurant, in `BorradorResena.kt` | A draft is one document that's rewritten whole every time. It's written to a `.tmp` file and then renamed, so if the app dies halfway the previous draft stays intact. | Lucas Galindo |
| Local file | `popularidad_por_hora.json` in `PopularidadRepository.kt` | The last full ranking with the time it was saved, read only when there is no network. | Lucas Galindo |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, Room | `campusbites.db`, tables `sitios_guardados`, `detalles_guardados`, `tiempos_espera`, `eventos_pendientes` and `reportes_espera_pendientes` (`Entidades.kt`, `Daos.kt`, `CampusDb.kt`) | Structured data that's queried and replaced by restaurant, plus the queues of pending events and reports. | Tomas Diaz |
| Preferences, DataStore | `SesionLocal.kt` (`"sesion"`) | The session is four loose values read when the app opens. | Tomas Diaz |
| Local file | `recomendaciones_cercanas.json` in `RecomendacionesRepository.kt` | The last "Picks near you" answer for the user, used only offline. | Tomas Diaz |

## 3e. Multi-threading strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Isolate | `Isolate.run` in `recommendations_service_adapter.dart` | JSON parsing runs off the UI thread, so the map never freezes. | Esteban Alvarado |
| Future with handler | Saves to SQLite, preferences and the outbox with `.then()` and `.catchError()` | Disk writes are fire-and-forget; the UI never waits for them and a failed write doesn't break the screen. | Esteban Alvarado |
| async/await | `TasteMapLoader.load()` | The loading steps read in order: location, cache, network, storage. | Esteban Alvarado |
| Stream | `Connectivity().onConnectivityChanged` in the Taste Map and Place Detail | The screens react the moment the connection changes. | Esteban Alvarado |

**BQ 6**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Coroutines on Dispatchers.IO | `withContext(Dispatchers.IO)` in `BorradorResena.kt` and `PopularidadRepository.kt` | Reading and writing files never happens on the UI thread, so typing a review doesn't stutter while the draft saves. | Lucas Galindo |
| Parallel coroutines with async | `EnvioPendientes.kt`: reviews go in their own `async` next to events and wait reports | They go to different endpoints and don't depend on each other, so sending them at the same time makes the sync shorter. | Lucas Galindo |
| Flow | Room queue (`observar()`) and DataStore (`perfil`, `favoritos`) | The UI updates by itself when the data changes, without asking again. | Lucas Galindo |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Application scope | `CoroutineScope(SupervisorJob() + Dispatchers.IO)` in `Contenedor.kt` | Work that must outlive a screen, like sending pending data, runs here. One failure doesn't cancel the rest. | Tomas Diaz |
| Dispatchers.Default | JSON to model mapping in `SpotsRepository.kt` | Converting the catalog is CPU work, so it stays off the main thread. | Tomas Diaz |
| async + Mutex | `EnvioPendientes.kt` | Events and reports are sent in parallel. The Mutex makes the second caller wait if the app and WorkManager start syncing at the same time, so the same batch isn't sent twice. | Tomas Diaz |
| CoroutineWorker | `SyncWorker.kt` | WorkManager runs the sync when the system detects network, even after the phone restarts. | Tomas Diaz |
| StateFlow | `EstadoRed.kt` | Screens react the moment the connection changes. | Tomas Diaz |

## 3f. Caching strategies

**BQ 14**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache | `lru_cache.dart`, used by `TasteMapLoader` | Built on a LinkedHashMap for O(1) reads, writes and eviction. Capacity 8 positions rounded to about 110 m, TTL 5 minutes: a student moves between a few campus spots and ratings don't change that fast. Avoids repeating the same request. | Esteban Alvarado |
| Image cache library | `cached_tile_provider.dart` with `cached_network_image` | Map tiles are saved on disk, so known areas load offline and the app makes fewer requests to OpenStreetMap. | Esteban Alvarado |

**BQ 6**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache | `LruCache` with size 3 and a 5 minute TTL in `PopularidadRepository.kt` | Only two keys are in use at any moment: the current hour ("Popular right now") and the full day ("Popular by hour"). The third slot covers the change of hour: when "hour-14" comes in, the one that leaves is "hour-13", which nobody asks for anymore. The LRU limits how many entries there are and the TTL decides if one is still fresh. `LruCache` is already thread-safe, so the old Mutex was removed. | Lucas Galindo |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache | `LruCache` of 20 restaurant details in `SpotsRepository.kt` | Reopening a restaurant during the same session doesn't read disk or parse JSON. Order: memory, then Room, then network. | Tomas Diaz |
| LRU cache | `LruCache` of 8 cells of about 110 m, valid for 3 minutes, in `RecomendacionesRepository.kt` | A student moves between a few spots on campus; coming back to one doesn't repeat the request. | Tomas Diaz |
| Map tile cache | osmdroid disk cache in `PantallaMapa.kt` | Areas of the campus already seen load without internet and the app makes fewer requests to OpenStreetMap. | Tomas Diaz |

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
- Reviewed and approved PR #35 of Lucas Galindo (BACKEND)

### Lucas Galindo

- Implement BQ6 best-for-you endpoint and coordinates in /spots (best_for_you_service.py, best_for_you_repository.py, best_for_you.py, schemas.py) in Backend — BACKEND #35
- Add the BQ6 card to the team dashboard (dashboard.html) in Backend — BACKEND #35
- Implement "Best for you right now" with the match calculated on the phone (MejorParaTiRepository.kt, MejorParaTi.kt, SeccionMejorParaTi.kt) in Kotlin app — front-kotlin #12
- Implement offline reviews with a Room queue and a draft file (ResenasRepository.kt, ResenasPendientes.kt, BorradorResena.kt, EnvioPendientes.kt) in Kotlin app — front-kotlin #12
- Save taste profile and favorites in DataStore (AlmacenGusto.kt, PantallaPerfilGusto.kt) in Kotlin app — front-kotlin #12
- Implement LruCache and offline file for the popularity ranking (PopularidadRepository.kt, PantallaPopularidad.kt) in Kotlin app — front-kotlin #12
- Unit tests for the BQ6 ranking (MejorParaTiTest.kt) in Kotlin app — front-kotlin #12
- Pull requests: front-kotlin #12 · BACKEND #35
- Reviewed and approved PR #8 of Tomas Diaz (front-kotlin)

### Tomas Diaz

- Implement BQ4 wait time endpoints with reportId idempotency and tests (wait_times_service.py, wait_times_repository.py, spots.py, test_wait_times.py) in Backend — BACKEND #34
- Implement the wait time card and offline reports (TiemposEsperaRepository.kt, TarjetaEspera.kt, PantallaDetalle.kt) in Kotlin app — front-kotlin #8
- Implement "Picks near you" with GPS and campus fallback (RecomendacionesRepository.kt, SeccionCercanos.kt, Ubicacion.kt) in Kotlin app — front-kotlin #8
- Implement sign in and sign up with saved session (PantallaLogin.kt, SesionRepository.kt, SesionLocal.kt, AuthInterceptor.kt) in Kotlin app — front-kotlin #8
- Implement offline mode with Room, WorkManager and connectivity monitoring (CampusDb.kt, Daos.kt, Entidades.kt, EnvioPendientes.kt, SyncWorker.kt, EstadoRed.kt) in Kotlin app — front-kotlin #8
- Implement the Taste Map with the real Uniandes area and backend coordinates (PantallaMapa.kt, MapSpotsData.kt) in Kotlin app
- Pull requests: front-kotlin #8 · BACKEND #34
- Reviewed and approved PR #12 of Lucas Galindo (front-kotlin)
