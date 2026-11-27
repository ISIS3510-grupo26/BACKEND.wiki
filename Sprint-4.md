## 1. Changes from Sprint 3

Changes made after the Sprint 3 review and the oral exam. Each member adds the rows of their own changes.

| # | Change | Why | Responsible | App |
|---|---|---|---|---|
| 1 | The Taste Map no longer stays loading when the GPS doesn't answer: after 12 s it uses the campus center | Offline or indoors a GPS fix can take minutes, and the map showed a spinner forever | Esteban Alvarado | Flutter |
| 2 | When the connection comes back, the Taste Map and Place Detail retry at 1, 3 and 6 s without a spinner | Android reports Wi-Fi a second or two before the network really works, so a single reload failed and the screen stayed offline | Esteban Alvarado | Flutter |
| 3 | While the Taste Map is online, the pages of its picks are saved in SQLite in the background | Tapping a pin offline showed "Couldn't load this place" for places the student had just seen on the map | Esteban Alvarado | Flutter |
| 4 | BQ14 events of a load that failed for lack of network go to the offline outbox even if the phone says it has Wi-Fi | With Wi-Fi without internet the events went to the queue and could be lost | Esteban Alvarado | Flutter |
| 5 | Offline banner also when the picks come from the LRU cache, failed map tiles load again, clearer offline messages, an old load can't replace a newer one, and the Place Detail never starts two loads at once | Found while testing eventual connectivity with airplane mode after Sprint 3 | Esteban Alvarado | Flutter |
| 6 | Reviews, wait times, preferences, profile and password handle the lack of internet | Sprint 3 corrections (front-flutter PR #26) | Gabriela Perdomo | Flutter |
| 7 | Favorites work offline first with Hive: the heart stays, the change is queued and sent when the network returns | Sprint 3 corrections (front-flutter PR #28 and #29) | Camilo Linares | Flutter |
| 8 | Login ignores a double tap and separates the offline message from the server error | Sprint 3 corrections (front-flutter PR #31) | Camilo Linares | Flutter |

## 2. Value proposition delivered

**Value proposition from Sprint 1:** *Gastro Match helps university students discover nearby restaurants with greater confidence by providing personalized recommendations based on their tastes, budget, available time, dietary preferences, and experiences from other students.* In the code the app is called CampusBites.

**How the implemented features deliver it**

| Part of the value proposition | What delivers it in the app | Sprint |
|---|---|---|
| Personalized recommendations based on tastes and dietary preferences | Taste Profile and Dietary Preferences saved on the phone; compatibility % per restaurant calculated from the profile and from students with similar tastes; the For You feed sorted by that match; "Why it fits your profile" on each restaurant | 2, 3 |
| Available time | "Best for you right now" ranks by the last reported wait (BQ4) and by taste match (BQ6); "In a rush" and "5 min walk" filters; walking minutes on every card and in Compare | 2, 3, 4 |
| Nearby and new places | Live Taste Map with the nearest highest rated places the student hasn't tried yet (BQ3); nearby open favorites (BQ5) | 2 |
| Budget | Budget filter and price on every card; Compare marks the cheapest option | 2, 4 |
| Experiences from other students | Reviews and ratings that students publish (BQ10), wait time reports (BQ4), "Popular right now" from what other students open (BQ11) | 2, 3 |
| Confidence before spending money | Compare puts two places side by side (match, rating, price, walk, wait, vegetarian) and says which one wins | 4 |
| Works on campus, where the signal comes and goes | Every screen keeps the last data it saw and says how old it is, actions are queued and sent when the network returns | 3, 4 |

**Does it work? The business questions measure it.** BQ9 (Sprint 4) closes the loop of the value proposition: it measures how many students who open a compatibility recommendation actually walk to that restaurant. BQ10 measures whether students trust the community enough to rate, BQ7 whether they keep using favorites month after month, and BQ13 and BQ14 whether reviews and the map fail in ways that would break that trust. All of them are in the team dashboard (`GET /dashboard` in the backend), fed by the telemetry the apps send.

**Revenue model.** The data behind the BQs is also what the revenue model sells. BQ11 (views and searches per restaurant and hour) and BQ12 (searches per weekday) tell a restaurant when a sponsored placement or a promotion reaches more students. BQ9 is the number a restaurant would pay for: how many students who were recommended a place by compatibility actually went there. Ads and sponsored placements are not in the app yet; the data they need is.

**First value proposition vs. final app.** The core promise (personalized discovery with trust from other students) was built and is measured. Some ideas from Sprint 1 changed or stayed out:
- *Short on time* (functional scenario 5) became the wait times, the "In a rush" filter and "Best for you right now" instead of a separate mode.
- *Compare two restaurants* (functional scenario 10) was added in Sprint 4.
- *Crowdsourced dietary tags* (PAS 6) are reduced to the vegetarian flag and the dietary preferences of the profile.
- *Who else is going* (functional scenario 9) and the social meal idea were left out: they need to share information about one student with others, and the team gave priority to finding a good place fast.
- Ads and sponsored placements are designed in the revenue model but not shown in the app.

## 3. Micro-optimizations

One subsection per member, with the same structure: problem, optimization, how it was measured, before and after, and logs.

### 3.1 Taste Map: tapping a pin rebuilds only what changes (Esteban Alvarado, Flutter)

**Problem.** The selected pin was a field of the Taste Map's `State`. Tapping a pin called `setState`, which rebuilt the whole screen: the `FlutterMap`, its `TileLayer` with every visible tile, the `MarkerLayer`, all the pins and the place card. On every rebuild it also created a new `CachedTileProvider` and ran `hasValidCoordinates` (a Vincenty distance) for every pick, even though the picks had not changed.

**Optimizations** (`lib/screens/taste_map_screen.dart`, front-flutter PR #37)
1. **The map is built once per load and reused.** `_buildMap()` runs when the picks arrive and the same widget instance is returned on every rebuild, so Flutter skips the whole map subtree when anything outside it changes (selection, connectivity banner).
2. **The selected pin lives in a `ValueNotifier<int>`.** Each pin is a small `_PinSlot` that listens to it and calls `setState` only when *it* becomes selected or stops being selected. A tap rebuilds 2 pins and the place card instead of the whole screen.
3. **Work moved out of `build()`.** Invalid pins are filtered once per load (one Vincenty distance per pick per load instead of per frame), and one tile provider is created per load instead of one per rebuild.

Before (`setState` rebuilds everything, work inside `build`):
```dart
TileLayer(
  tileProvider: CachedTileProvider(),          // a new provider on every rebuild
  ...
),
MarkerLayer(markers: [
  for (var i = 0; i < picks.length; i++)
    if (hasValidCoordinates(picks[i], userLat, userLng))   // Vincenty per pick, per rebuild
      Marker(child: _Pin(
        selected: i == _selected,
        onTap: () => setState(() => _selected = i),         // rebuilds the whole screen
      )),
]),
```

After (map built once per load, each pin listens by itself):
```dart
final _selection = ValueNotifier<int>(0);
Widget? _map;                                   // built in _load(), returned as is by build()

class _PinSlotState extends State<_PinSlot> {
  late bool _selected = widget.selection.value == widget.index;

  void _onSelectionChanged() {
    final selected = widget.selection.value == widget.index;
    if (selected != _selected) setState(() => _selected = selected);   // only 2 pins per tap
  }
  ...
}
```

**How it was measured.** Profiling tool: the **Flutter timeline** recorded in **profile mode** (the mode Flutter recommends for performance work) by `integration_test` with `binding.traceAction`, on the Android emulator (Pixel, API 36). The test `integration_test/taste_map_perf_test.dart` opens the Taste Map with 18 picks and taps every pin twice (36 taps). The driver `test_driver/perf_driver.dart` writes, for each run, the full timeline (`*.timeline.json`, opens in Flutter DevTools or in Perfetto) and Flutter's `TimelineSummary` (`*.timeline_summary.json`). A second trace of the same taps runs with `debugProfileBuildsEnabled`, which adds one timeline event per widget build, to count which widgets rebuild on each tap. Each version was run 3 times; the table shows the median.

```
flutter drive --profile --no-dds --driver=test_driver/perf_driver.dart --target=integration_test/taste_map_perf_test.dart
```

**Results**

| Metric | Before (median) | After (median) | Change |
|---|---|---|---|
| Widgets rebuilt per tap | 513 | 84 | -84% |
| `FlutterMap` + `TileLayer` + `MarkerLayer` rebuilt per tap | 3 | 0 | -100% |
| Map tiles (`Tile`) rebuilt per tap | 12 | 0 | -100% |
| Pins (`_Pin`) rebuilt per tap | 18 | 2 | -89% |
| Average frame build time (ms) | 5.35 | 3.64 | -32% |
| 90th percentile frame build time (ms) | 10.49 | 6.89 | -34% |
| 99th percentile frame build time (ms) | 15.28 | 11.08 | -28% |
| Garbage collection time on the UI thread (ms) | 25.9 | 11.6 | -55% |
| Average frame build time with build profiling on (ms) | 20.82 | 4.75 | -77% |
| Frames over the 16 ms build budget, with build profiling on | 22 | 0 | -100% |

Each run separately is in [`docs/profiling/taste_map/README.md`](https://github.com/ISIS3510-grupo26/front-flutter/blob/esteban-sprint4/docs/profiling/taste_map/README.md).

![Taste Map profiling before and after](images/sprint4/taste_map_profiling.png)

**What the numbers show.** The widget rebuild count is the direct effect: on every tap the map, its tile layer, its 12 visible tiles and all 18 pins stopped rebuilding, and only the two pins that change and the place card do. That work disappearing from the UI thread is what lowers the frame build time by about a third (5.35 → 3.64 ms on average, 10.49 → 6.89 ms at the 90th percentile) and halves the garbage collection on the UI thread, because each tap no longer allocates a new widget tree for the map. With build profiling on, every rebuilt widget costs more, so the gap grows: before, 22 frames went over the 16 ms budget; after, none. The 18 picks are more than the 5 the backend usually returns, so with real data the absolute numbers are smaller, but the work saved per pin is the same. Raster times are not compared: this change touches what is built, not what is painted, and on the emulator the raster thread varies between runs for unrelated reasons.

**Logs.** The summaries of the 6 runs, the widget rebuild counts and the full timelines of the first run are in front-flutter, folder [`docs/profiling/taste_map`](https://github.com/ISIS3510-grupo26/front-flutter/tree/esteban-sprint4/docs/profiling/taste_map). Load a `*.timeline.json` in DevTools (Performance, Load data) to see the frames.

## 4. New views

One new view per member; each member adds their row.

| View | Responsible | App | What it shows |
|---|---|---|---|
| Compare (`compare_screen.dart`) and its picker (`compare_picker_sheet.dart`) | Esteban Alvarado | Flutter | Two restaurants side by side: taste match, rating, price, walk, wait reported now, vegetarian and cuisine, with the winner of each row in green, the verdict and buttons to open either place. It opens from the Compare button of any restaurant page; the picker searches the catalog on the phone and shows the recent comparisons. |

## 5. Functionalities of the app

### a. Features by sprint

**Sprint 4** (each member adds their rows)

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Compare two restaurants: new view, picker with search and recent comparisons, Compare button on every restaurant page | Esteban Alvarado | Flutter |
| 2 | BQ9: the app follows the recommendations opened from "Best for you right now" and the feed sorted by match, and detects the visit by GPS while the app is open ("You made it to …") | Esteban Alvarado | Flutter |
| 3 | BQ9 endpoint `GET /api/v1/analytics/recommendation-visits` and its card in the team dashboard | Esteban Alvarado | Backend |
| 4 | Micro-optimization of the Taste Map with profiling evidence | Esteban Alvarado | Flutter |

**Sprint 3**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Offline Taste Map and Place Detail with automatic reconnection; Service Adapter for the recommendations endpoint; BQ14 map display report; team dashboard; Unicode-safe passwords | Esteban Alvarado | Flutter + Backend |
| 2 | BQ6 "Best for you right now" (endpoint and Kotlin section); offline reviews with draft; taste profile and favorites in DataStore; offline "Popular by hour" | Lucas Galindo | Backend + Kotlin |
| 3 | BQ6 "Best for you right now" and "Popular right now" in Flutter, "By hour" screen, search, persistent telemetry queue, directions and share | Camilo Linares | Flutter |
| 4 | BQ4 wait times (endpoints and card, reports offline), "Picks near you", sign in and sign up, offline mode with Room and WorkManager, Taste Map in Kotlin | Tomas Diaz | Backend + Kotlin |
| 5 | BQ13 review crashes (endpoint, dashboard card, attempts tracking), review drafts, offline aware Write review, compatibility % offline | Gabriela Perdomo | Backend + Flutter |

**Sprint 2**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | BQ11 hourly analytics endpoint and "Popular by hour" screen | Lucas Galindo | Backend + Kotlin |
| 2 | BQ3 nearby untried picks endpoint and live Taste Map with GPS, OpenStreetMap and the summary card | Esteban Alvarado | Backend + Flutter |
| 3 | Authentication with favorites sync; BQ5 nearby open favorites and BQ7 telemetry | Camilo Linares | Backend + Flutter |
| 4 | BQ1 and BQ2 telemetry and endpoints; restaurant catalog and detail from the backend with offline fallback | Tomas Diaz | Backend + Kotlin |
| 5 | BQ12 weekday searches endpoint and screen | Alejandro Vides | Backend + Kotlin |
| 6 | Reviews endpoint and BQ10; change password; restaurant page from the backend; Write review screen | Gabriela Perdomo | Backend + Flutter |

### b. Business questions of Sprint 4

One new BQ per member, from the Sprint 1 list; each member adds their row.

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 9 | Esteban Alvarado | Type 3 | *What is the rate of users that visit restaurants based on the app's compatibility recommendations each month?* The value proposition promises recommendations students trust enough to act on, and this is the only BQ that checks the action, not the click. The app sends `recommendation_open` when a student opens a place from "Best for you right now" or from the feed sorted by their match, and `recommendation_visit` when the phone gets within 100 m of that place in the next 4 hours. The backend reports, per month, how many students opened recommendations, how many of them went, the rate and the most visited places. It is in the team dashboard. It is also the number the revenue model can sell to restaurants. |

### c. Eventual connectivity strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Network first with local fallback | `compare_loader.dart` | Without network each side of Compare comes from the page saved in SQLite (`spot_details`) and the waits from the last BQ4 list saved, with "Offline · pages saved at HH:mm" | Esteban Alvarado |
| Graceful degradation per side | `compare_loader.dart`, `compare_screen.dart` | If one place was never opened, its column says it isn't saved and the other still shows; with nothing saved the screen explains it loads by itself when back online | Esteban Alvarado |
| Telling network errors apart from server errors | `compare_loader.dart` (`isNetworkError`) | A server error shows "Couldn't load this comparison." with Retry and never old data, so a real failure isn't hidden | Esteban Alvarado |
| Automatic retry on reconnection | Connectivity stream in `compare_screen.dart` with `retryAfterReconnect` | Compare reloads by itself at 1, 3 and 6 s; a reload that is still offline doesn't change what the student sees | Esteban Alvarado |
| Offline first | `compare_picker_sheet.dart` | The picker and "Recent comparisons" only use the catalog and SQLite on the phone | Esteban Alvarado |
| Store and forward | BQ9 events through `telemetry_queue.dart` (file); candidates in SQLite | A visit detected offline is sent when the network returns, and a recommendation opened before closing the app can still become a visit | Esteban Alvarado |

### d. Local storage strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, sqflite | `campus_bites.db` version 3, table `comparisons` (`comparison_history.dart`) | Recent comparisons are ordered by date and trimmed to 10 with one SQL statement, inside the same transaction as the insert. The same pair in either order is one row (`pair_id`) | Esteban Alvarado |
| Relational database, sqflite | Table `recommendation_candidates` (`recommendation_visit_tracker.dart`) | Candidates must survive closing the app (the student opens a recommendation, closes CampusBites and walks there) and are deleted by age with a query | Esteban Alvarado |
| Explicit migration | `local_database.dart`, `onUpgrade` from 2 to 3 | Phones with Sprint 3 keep their saved picks, pages and BQ6 ranking instead of starting over | Esteban Alvarado |

### e. Multi-threading strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Parallel futures (`Future.wait` over a record) | `CompareLoader.load()` | The two pages and the wait times are three independent requests; they run at the same time, so Compare waits for the slowest one instead of the sum | Esteban Alvarado |
| Isolate | `Isolate.run(buildSpotComparison)` in `compare_loader.dart` | The table is built from two full pages (with reviews) off the UI thread, so opening Compare never stutters | Esteban Alvarado |
| Future with handler | `.catchError()` when saving pages, waits and the comparison | Disk writes are fire-and-forget; the screen never waits for them | Esteban Alvarado |
| Single flight (shared Future) | `RecommendationVisitTracker.checkForVisits()` | Opening the app, coming back to it and the 2 minute timer can ask together; they share one GPS read and a visit is never sent twice | Esteban Alvarado |
| Timer | `startWatching()` / `stopWatching()` in `recommendation_visit_tracker.dart` | Checks every 2 minutes only while the app is in the foreground and there are candidates | Esteban Alvarado |

### f. Caching strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache of restaurant pages | `CompareLoader`, reusing `lru_cache.dart`, capacity 6, TTL 5 min | A student compares A with B, then A with C, and goes back to a page: none of those asks for the same page again. 6 covers three comparisons; 5 minutes keeps ratings fresh | Esteban Alvarado |
| LRU cache of wait times | `CompareLoader`, capacity 1, TTL 2 min | The BQ4 list is the same for every comparison; 2 minutes because waits change fast | Esteban Alvarado |

## Contributions

### Esteban Alvarado

- Implement BQ9 events and visit tracker with GPS only while the app is open (telemetry_event.dart, recommendation_visit_tracker.dart, for_you_screen.dart, home_shell.dart) in Flutter app — front-flutter #32
- Implement Compare two restaurants, new view and picker (compare_screen.dart, compare_picker_sheet.dart, place_detail_screen.dart) in Flutter app — front-flutter #33
- Implement Compare loader with Future.wait, isolate, LRU caches and SQLite history (compare_loader.dart, spot_comparison.dart, comparison_history.dart, local_database.dart) in Flutter app — front-flutter #34
- Implement eventual connectivity for Compare and BQ9 (compare_loader.dart, compare_screen.dart, recommendation_visit_tracker.dart) in Flutter app — front-flutter #35
- Micro-optimization of the Taste Map with profiling before and after (taste_map_screen.dart, taste_map_perf_test.dart, perf_driver.dart) in Flutter app — front-flutter #37
- Implement BQ9 endpoint, dashboard card and tests (analytics.py, analytics_service.py, telemetry_repository.py, schemas.py, dashboard.html, test_recommendation_visits.py) in Backend — BACKEND #40
- Sprint 4 milestone, issues, the SPRINT 4 Kanban board and this wiki page — BACKEND #41
- Pull requests: front-flutter #37 · BACKEND #42
- Reviewed, approved and merged PR #51 of Camilo Linares (BACKEND) and PR #40 of Camilo Linares (front-flutter)
- Merged PR #48 of Tomas Diaz (BACKEND) and left a written review

### Lucas Galindo

- Implement BQ5 and BQ7 with favorites saved in the account (FavoritosRepository.kt, FavoritosLocal.kt, TelemetriaCargas.kt, CampusBitesApi.kt) in Kotlin app — front-kotlin #17, #18
- Implement the new view "Open near you" (AbiertosCercaRepository.kt, AbiertoCerca.kt, PantallaAbiertosCerca.kt, CampusBitesViewModel.kt) in Kotlin app — front-kotlin #17
- Micro-optimization of the restaurant list with its test (SpotsParaUi.kt, MicroOptimizacionSpotsTest.kt) in Kotlin app — front-kotlin #17
- Add tests for the BQ6 score with wait and taste (test_best_for_you.py) in Backend — BACKEND #46, #47
- Pull requests: front-kotlin #17 · BACKEND #46
- Reviewed and merged PR #19 of Tomas Diaz (front-kotlin) and PR #42 of Esteban Alvarado (BACKEND)

### Tomas Diaz

- Implement the new view "Best time to go" with Room and offline mode (MejorHoraRepository.kt, EsperasPorHora.kt, MejorHora.kt, PantallaMejorHora.kt, CampusDb.kt) in Kotlin app — front-kotlin #19, #20
- Micro-optimization of the search (Perfilado.kt, SpotsRepository.kt, PantallaParaTi.kt) in Kotlin app — front-kotlin #19, #21
- Implement the "Best time to go" endpoint, its dashboard card, a script to simulate wait reports and tests (wait_times_service.py, wait_times_repository.py, analytics.py, schemas.py, dashboard.html, simulate_wait_reports.py, test_best_time_to_go.py) in Backend — BACKEND #48, #49, #50
- Pull requests: front-kotlin #19 · BACKEND #48
- Reviewed and merged PR #17 of Lucas Galindo (front-kotlin) and PR #46 of Lucas Galindo (BACKEND)

### Camilo Linares

- Implement offline first favorites with Hive, a queue of pending changes and a single sync at a time (favorites_local_store.dart, favorites_controller.dart) in Flutter app — front-flutter #28, #29
- Show the restaurant photo with the image cache in Best for you, Popular right now and By hour (spot_photo.dart, for_you_section.dart, popular_by_hour_screen.dart) in Flutter app — front-flutter #30
- Separate the offline message from the server error in login and ignore double taps (login_screen.dart) in Flutter app — front-flutter #31
- Implement the new view "All reviews" with pagination, LRU cache, offline copy in Hive and Helpful offline (all_reviews_screen.dart, all_reviews_loader.dart, reviews_service.dart, reviews_local_store.dart, helpful_queue.dart) in Flutter app — front-flutter #38, #40
- Implement BQ8 review interactions event (review_interactions.dart, telemetry_event.dart) in Flutter app — front-flutter #40
- Implement BQ8 endpoint and dashboard card, paginated reviews and idempotent Helpful votes (analytics.py, analytics_service.py, reviews_repository.py, spots.py, db.py, dashboard.html, seed_dashboard.py) in Backend — BACKEND #43, #44, #51
- Pull requests: front-flutter #28, #29, #30, #31, #40 · BACKEND #51
- Reviewed in writing and merged PR #37 of Esteban Alvarado (front-flutter)

### Gabriela Perdomo

- Sprint 3 corrections: reviews, wait times, preferences, profile and password without internet in Flutter app — front-flutter #26
- Pull requests: front-flutter #26
