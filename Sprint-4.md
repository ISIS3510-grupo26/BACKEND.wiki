## 0. Ethics Video
[![Sprint 4 Ethics Video](https://github.com/user-attachments/assets/1d8cb93f-6a16-4409-94f7-95c1823a1210)](https://youtu.be/UQqTCXNTOuQ)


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
| 7 | Favorites work offline first with Hive: the heart stays as the student left it, the change is queued and sent when the network returns, and Saved shows the copy on the phone with "Offline · saved places from HH:mm" | Offline the heart reverted on any error and Saved showed "Couldn't load your saved places" because there was no local copy (front-flutter PR #28 and #29) | Camilo Linares | Flutter |
| 8 | Login shows a single error under the form, ignores a double tap and separates the offline message from the server error | Old SnackBars stayed on screen, a double tap sent the form twice and every failure looked the same (front-flutter PR #31) | Camilo Linares | Flutter |
| 9 | Restaurant photos in Best for you, Popular right now and By hour use `SpotPhoto` with `CachedNetworkImage` | Photos were downloaded again on every scroll and didn't show offline (front-flutter PR #30) | Camilo Linares | Flutter |

## 2. Value proposition delivered

**Value proposition from Sprint 1:** *Gastro Match helps university students discover nearby restaurants with greater confidence by providing personalized recommendations based on their tastes, budget, available time, dietary preferences, and experiences from other students.* In the code the app is called CampusBites.

**How the implemented features deliver it**

| Part of the value proposition | What delivers it in the app | Sprint |
|---|---|---|
| Personalized recommendations based on tastes and dietary preferences | Taste Profile and Dietary Preferences saved on the phone; compatibility % per restaurant calculated from the profile and from students with similar tastes; the For You feed sorted by that match; "Why it fits your profile" on each restaurant | 2, 3 |
| Available time | "Best for you right now" ranks by the last reported wait (BQ4) and by taste match (BQ6); "In a rush" and "5 min walk" filters; walking minutes on every card and in Compare; "Best time to go" tells at what hour each restaurant has the shortest line, so the student can plan around their classes (BQ15) | 2, 3, 4 |
| Nearby and new places | Live Taste Map with the nearest highest rated places the student hasn't tried yet (BQ3); nearby open favorites (BQ5) | 2 |
| Budget | Budget filter and price on every card; Compare marks the cheapest option | 2, 4 |
| Experiences from other students | Reviews and ratings that students publish (BQ10); All reviews with sort, stars, search and Helpful votes (BQ8); wait time reports (BQ4), "Popular right now" from what other students open (BQ11) | 2, 3, 4 |
| Confidence before spending money | Compare puts two places side by side (match, rating, price, walk, wait, vegetarian) and says which one wins | 4 |
| Works on campus, where the signal comes and goes | Every screen keeps the last data it saw and says how old it is, actions are queued and sent when the network returns | 3, 4 |

**Does it work? The business questions measure it.** BQ9 (Sprint 4) closes the loop of the value proposition: it measures how many students who open a compatibility recommendation actually walk to that restaurant. BQ8 (Sprint 4) measures whether students read and use the experiences of other students when they open a restaurant. BQ10 measures whether students trust the community enough to rate, BQ7 whether they keep using favorites month after month, and BQ13 and BQ14 whether reviews and the map fail in ways that would break that trust. All of them are in the team dashboard (`GET /dashboard` in the backend), fed by the telemetry the apps send.

**Revenue model.** The data behind the BQs is also what the revenue model sells. BQ11 (views and searches per restaurant and hour) and BQ12 (searches per weekday) tell a restaurant when a sponsored placement or a promotion reaches more students. BQ9 is the number a restaurant would pay for: how many students who were recommended a place by compatibility actually went there. Ads and sponsored placements are not in the app yet; the data they need is. BQ15 (average wait per restaurant and hour) also shows a restaurant the hours when it is empty, which is when a promotion would bring more students.

**First value proposition vs. final app.** The core promise (personalized discovery with trust from other students) was built and is measured. Some ideas from Sprint 1 changed or stayed out:
- *Short on time* (functional scenario 5) became the wait times, the "In a rush" filter, "Best for you right now" and "Best time to go" (when to go to avoid the line) instead of a separate mode.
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

### 3.2 Reviews and HomeShell: building only what changes (Camilo Linares, Flutter)

**Problem.** Two screens built much more than what changed or what the student could see:
- **Restaurant page.** The page built every review as a child of its list, with a `for ... _ReviewCard` inside `SliverList.list` (`place_detail_screen.dart:582` in commit 56661ba). With 200 reviews the page kept 200 cards alive and laid out their text on every rebuild.
- **HomeShell.** One `ListenableBuilder` over `Listenable.merge([_favorites, _preferences])` rebuilt the `IndexedStack` with the 4 tabs on every `notifyListeners` (`home_shell.dart:489` in commit bebac72). Every tap on a heart fires one or two, so For You, Saved, Taste Map and Profile all rebuilt even though Taste Map and Profile don't use favorites.

**Optimizations** (`lib/screens/place_detail_screen.dart`, `lib/screens/home_shell.dart`, branch `perf/reviews-list`)
1. **The restaurant page shows only the first 5 reviews.** `_previewReviews = 5` (line 74), taken at line 289 and built with `SliverList.builder` (line 597). A "See all reviews (N)" button (line 620) opens the new All reviews view, which paginates, and sends the BQ8 `open_all` interaction.
2. **Each tab of the HomeShell listens only to what it uses** (`home_shell.dart:485-544`). For You listens to `_forYouInputs`, Saved to `_favorites`, Taste Map to nothing, and Profile already listened to the preferences by itself. Gabriela's memoization of For You stays as it was.

Before (every review is a child of the page, one listener for the 4 tabs):
```dart
SliverList.list(children: [
  ...
  for (final review in reviews) _ReviewCard(review: review),   // 200 cards
]),

ListenableBuilder(
  listenable: Listenable.merge([_favorites, _preferences]),
  builder: (context, _) => IndexedStack(
    index: _tab,
    children: [forYou, saved, tasteMap, profile],              // 4 tabs per heart tap
  ),
),
```

After (5 reviews built lazily, each tab listens by itself):
```dart
static const _previewReviews = 5;
final preview = reviews.take(_previewReviews).toList();
SliverList.builder(
  itemCount: preview.length,
  itemBuilder: (context, i) => _ReviewCard(review: preview[i]),   // "See all reviews (N)" opens the rest
),

IndexedStack(index: _tab, children: [
  ListenableBuilder(listenable: _forYouInputs, builder: (_, __) => forYou),
  ListenableBuilder(listenable: _favorites, builder: (_, __) => saved),
  tasteMap,                                                    // listens to nothing
  profile,                                                     // listens to preferences by itself
]),
```

**How it was measured.** Profiling tool: the **Flutter timeline** recorded in **profile mode** by `integration_test` with `binding.traceAction`, on a physical Android phone. The test `integration_test/place_detail_perf_test.dart` opens a restaurant with 200 seeded reviews and does 5 loads, 30 rebuilds and 80 drags. The test `integration_test/home_shell_perf_test.dart` taps the heart of the first card 20 times. The script `docs/profiling/count_rebuilds.py` (generalized so it works for any test) counts which widgets rebuild from the timeline. The screenshots come from Flutter DevTools, Performance with "Trace widget builds" and CPU Profiler in Bottom up; for them the same scenario runs without `traceAction` (`PERF_DEVTOOLS`) and waits for the call to `ext.campus_bites.startPerf` before starting (`PERF_WAIT_FOR_START`). Each version was run 3 times; the tables show the average. Commits: restaurant page before 56661ba and after 5342adf; HomeShell before bebac72.

```
flutter drive --profile --no-dds --driver=test_driver/perf_driver.dart --target=integration_test/place_detail_perf_test.dart
flutter drive --profile --no-dds --driver=test_driver/perf_driver.dart --target=integration_test/home_shell_perf_test.dart
```

**Results (restaurant page)**

| Metric | Before | After | Change |
|---|---|---|---|
| `_ReviewCard` built during the scroll | 41 | 9 | -78% |
| 99th percentile frame build time, 30 rebuilds (ms) | 13.34 | 9.73 | -27% |
| 90th percentile frame build time (ms) | 7.20 | 6.44 | -11% |
| Average frame build time (ms) | 3.32 | 3.19 | -4% |
| Worst frame (ms) | 13.58 | 17.09 | +26% (noise) |
| Widgets per rebuild | 556 | 617 | +11% |
| Load: average / 99th percentile (ms) | 4.06 / 14.48 | 4.07 / 16.93 | no improvement |
| CPU in `_NativeParagraph._layout` (ms) | 36.3 | 9.4 | -74% |
| CPU in `updateSemantics` (ms) | 42.2 | 13.5 | -68% |
| CPU in `ParagraphBuilder.build` (ms) | ~32.7 | 8.2 | -75% |
| CPU samples | 3,745 / 1.4 s | 3,254 / 1.3 s | |

![Reviews profiling before and after](images/sprint4/reviews_list_profiling.png)

**Results (HomeShell)**

| Metric | Before | After | Change |
|---|---|---|---|
| Widgets rebuilt per tap | 1,751 | 1,517 | -13% |
| Taste Map / Profile / `IndexedStack` rebuilt per tap | 1 / 1 / 1 | 0 / 0 / 0 | -100% |
| 99th percentile frame build time of the tap (ms) | 21.90 | 21.19 | -3% |
| Worst frame (ms) | 26.88 | 25.55 | -5% |
| Frames over 16 ms | 13.67 | 15.33 | +12% (noise) |
| CPU samples | 4,579 / 1.9 s | 4,440 / 1.9 s | about the same |

![HomeShell profiling before and after](images/sprint4/home_shell_profiling.png)

**What the numbers show.** On the restaurant page the direct effect is in the reviews and their text: 78% fewer `_ReviewCard` built and about 70% less CPU laying out paragraphs and updating semantics, because the page no longer keeps 200 reviews alive. The frame time improves less (-27% at the 99th percentile, -4% on average) because `SliverList.list` was already lazy in layout and paint; the gain is in building less, laying out less text and memory. The load doesn't change, because the reviews already came in the same response. The scroll is not comparable: the new page is short, so the 80 drags reach the end and paint the overscroll effect (155 frames against 73), which is also why the worst frame and the widgets per rebuild go up. In DevTools the before is frame 355 (Build 2.3 · Layout 2.5 · Paint 1.6 · Raster 10.1 ms) and the after frame 326 (Build 3.3 · Layout 2.8 · Raster 12.5 ms); a single frame is an example, the comparison is the table. In the HomeShell, Taste Map, Profile and the `IndexedStack` stopped rebuilding on every heart tap. The frame time barely moves because about 1,500 of the 1,517 widgets that still rebuild belong to For You itself; the next step is to rebuild only the card that changed, noted in the README. In DevTools the before is frame 2049 (jank, Build 15.6 ms), and the after a typical tap (frame 2066, Paint 1.1 · Raster 6.6 ms, no jank) and the first tap (frame 2060, Build 26.8 ms, startup cost).

**Logs.** The 3 runs of each version, `frame_times.csv`, the full timelines of the first run (`timelines_run1.zip`), the DevTools screenshots and a README are in front-flutter, branch `perf/reviews-list`, folders [`docs/profiling/reviews_list`](https://github.com/ISIS3510-grupo26/front-flutter/tree/perf/reviews-list/docs/profiling/reviews_list) and [`docs/profiling/home_shell_rebuilds`](https://github.com/ISIS3510-grupo26/front-flutter/tree/perf/reviews-list/docs/profiling/home_shell_rebuilds), each with `before/` and `after/`. Load a timeline in DevTools (Performance, Load data) to see the frames.


### 3.3 For You search: the feed is calculated only when the search really changes (Gabriela Perdomo, Flutter)

**Problem.** For You listened to the search box with `_search.addListener(() => setState(() {}))`. A `TextEditingController` notifies on every change of its value, and the value is the text **and** the selection, so moving the cursor, selecting a word or a space at the end also called `setState`. Every `setState` ran the whole `build()`, and `build()` calculated the feed again from zero (filter the spots, copy each one with its compatibility %, sort by match and order by distance when it rains) and built every visible `SpotCard` again, even when the feed was the same as one frame before. It is the screen of quality scenario 1 of Sprint 1 (fast recommendation update when the student changes what they are looking for).

**Optimizations** (`lib/screens/for_you_screen.dart`, front-flutter PR #41)
1. **Only rebuild for a change the student can see.** `_onSearchChanged` keeps the trimmed query and whether the box is empty (for the clear button); if neither changed it returns without `setState`.
2. **Memoization of the feed and its cards.** `build()` puts everything the feed depends on in a record. If it is equal to the last one, the same feed and the same `SpotCard` objects are reused; Flutter sees the same widget instance and skips that subtree.

Before:
```dart
_search.addListener(() => setState(() {}));
...
final query = _search.text.trim();
var feed = [
  for (final spot in widget.spots)
    if (searching ? spot.matchesSearch(query) : _activeFilters.every(spot.matchesFilter))
      scores?[spot.id] == null ? spot : spot.copyWith(affinityPercent: scores![spot.id]),
];
if (scores != null) feed.sort((a, b) => b.affinityPercent.compareTo(a.affinityPercent));
feed = orderForWeather(feed, weather);
...
itemBuilder: (context, index) => SpotCard(spot: feed[index], ...),
```

After:
```dart
void _onSearchChanged() {
  final query = _search.text.trim();
  final empty = _search.text.isEmpty;
  if (query == _query && empty == _searchBoxEmpty) return; // cursor, selection, space at the end
  setState(() {
    _query = query;
    _searchBoxEmpty = empty;
  });
}
...
final inputs = (widget.spots, scores, query, _filtersVersion, weather, openSpot, widget.onToggleSaved);
if (inputs != _feedInputs) {
  _feedInputs = inputs;
  _feed = Timeline.timeSync('ForYouFeed', () { /* filter, match %, sort, rain */ });
  _cards = [for (final spot in _feed) SpotCard(key: ValueKey(spot.id), spot: spot, ...)];
}
...
itemBuilder: (context, index) => cards[index], // same instance: Flutter skips the rebuild
```

The record works because `HomeShell` always gives a new list of spots or a new map of scores when they change (it never edits them in place). `_filtersVersion` goes up on every filter toggle because `_activeFilters` is a `Set` edited in place.

**How it was measured.** Profiling tool: the **Flutter timeline** recorded in **profile mode** by `integration_test` with `binding.traceAction`, on a real phone (Samsung Galaxy Z Flip5, Android 16), 3 runs before and 3 after. The test `integration_test/for_you_search_perf_test.dart` opens For You with 60 spots, each with a different match %, while it rains, and changes the search box 32 times: types "burger" letter by letter, moves the cursor 3 times after each letter, adds a space at the end and deletes letter by letter. `ForYouFeed` is a `Timeline.timeSync` event around the feed calculation (in both versions), so the timeline shows how many times the feed was calculated and how long it took. A second recording with `debugProfileBuildsEnabled` counts the widgets built. `profiling.py` turns the timelines into the table.

```
flutter drive --profile --no-dds --driver=test_driver/perf_driver.dart --target=integration_test/for_you_search_perf_test.dart
python docs/profiling/for_you_search/profiling.py collect before 1
python docs/profiling/for_you_search/profiling.py table
```

Before = commit `f9aee11`, after = commit `883fbad`.

**Results** (per change of the search box, median of 3 runs)

| Metric | Before (median) | After (median) | Change |
|---|---|---|---|
| Times the feed was calculated (`ForYouFeed`) | 0.59 | 0.38 | -36% |
| Time inside `ForYouFeed` (ms) | 0.126 | 0.051 | -60% |
| Widgets rebuilt | 371.6 | 270 | -27% |
| `SpotCard` rebuilt | 2.5 | 1.5 | -40% |
| `Text` rebuilt | 21.53 | 14.88 | -31% |
| Average frame build time (ms) | 4.24 | 3.69 | -13% |
| Average frame build time with build profiling on (ms) | 5.85 | 4.06 | -31% |
| 99th percentile frame build time (ms) | 16.67 | 24.2 | +45% |

Each run separately is in [`docs/profiling/for_you_search/README.md`](https://github.com/ISIS3510-grupo26/front-flutter/blob/main/docs/profiling/for_you_search/README.md).

![before](https://github.com/user-attachments/assets/90d3f177-e973-40bf-9e34-257dd9c0a102)

![after](https://github.com/user-attachments/assets/4307a341-c6f6-4d6b-9d85-4d7ebbcb1cd3)


**What the numbers show.** After the optimization the feed is calculated 12 times in the 32 changes (0.38 per change), exactly the changes where the search text really changes (6 letters typed and 6 deleted); the 18 cursor moves, the space and removing that space no longer do anything. Before it was 19 times: on a real phone several notifications that arrive in the same frame produce a single build, so not all 32 became a rebuild, but the cursor moves still did. With less work the time spent calculating the feed drops 60%, a quarter of the widgets are no longer built and the average frame is faster. The 99th percentile and the worst frame are the 2 or 3 frames per run where the screen switches between the feed and the search results (first letter and empty box), rebuilt in both versions; with only 64 frames per run they depend on one frame and moved in the other direction. They stay the cost of that switch, not of the cursor moves.

**Logs.** The summaries of the 6 runs, `results.csv` and the full timelines of the first run are in front-flutter, folder [`docs/profiling/for_you_search`](https://github.com/ISIS3510-grupo26/front-flutter/tree/main/docs/profiling/for_you_search). The `*.timeline.json` files open in Perfetto (ui.perfetto.dev, Open trace file); searching `ForYouFeed` shows each calculation.


## 4. New views

One new view per member; each member adds their row.

| View | Responsible | App | What it shows |
|---|---|---|---|
| Compare (`compare_screen.dart`) and its picker (`compare_picker_sheet.dart`) | Esteban Alvarado | Flutter | Two restaurants side by side: taste match, rating, price, walk, wait reported now, vegetarian and cuisine, with the winner of each row in green, the verdict and buttons to open either place. It opens from the Compare button of any restaurant page; the picker searches the catalog on the phone and shows the recent comparisons. |
| All reviews (`all_reviews_screen.dart`) | Camilo Linares | Flutter | Every review of a restaurant, with chips to sort (newest, highest, lowest, most helpful) and to filter by stars, search with a 300 ms debounce, more pages when the student reaches the end and a Helpful button with its counter. It opens from "Student Reviews (N)" and from "See all reviews (N)" on the restaurant page. Offline it shows the saved copy, and sort, stars and search work on it. |
| Best time to go (`best_time_screen.dart`) | Gabriela Perdomo | Flutter | BQ15: the calmest hour on campus with one bar per hour, and for each restaurant the hour to go and the hour to avoid with their average wait, what the line usually is at the current hour and its bars. Windows of 7 days and 4 weeks and pull to refresh. It opens from the Best time button of Wait times now; offline it shows the copy saved on the phone with the time it was saved and reloads by itself when the network returns |

## 5. Functionalities of the app

### a. Features by sprint

**Sprint 4** (each member adds their rows)

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | Compare two restaurants: new view, picker with search and recent comparisons, Compare button on every restaurant page | Esteban Alvarado | Flutter |
| 2 | BQ9: the app follows the recommendations opened from "Best for you right now" and the feed sorted by match, and detects the visit by GPS while the app is open ("You made it to …") | Esteban Alvarado | Flutter |
| 3 | BQ9 endpoint `GET /api/v1/analytics/recommendation-visits` and its card in the team dashboard | Esteban Alvarado | Backend |
| 4 | Micro-optimization of the Taste Map with profiling evidence | Esteban Alvarado | Flutter |
| 5 | All reviews: new view with pages, sort, stars, search and Helpful votes that work offline | Camilo Linares | Flutter |
| 6 | BQ8: the app sends one `review_interaction` per action and visit (open all, sort, filter, search, helpful) | Camilo Linares | Flutter |
| 7 | BQ8 endpoint `GET /api/v1/analytics/review-interactions` and its card in the team dashboard; reviews endpoint with pages, sort, stars and search; Helpful votes that can be sent twice safely | Camilo Linares | Backend |
| 8 | Micro-optimization of the restaurant page and the HomeShell with profiling evidence | Camilo Linares | Flutter |
| Best time to go (`best_time_screen.dart`) | Gabriela Perdomo | Flutter | BQ15: the calmest hour on campus with one bar per hour, and for each restaurant the hour to go and the hour to avoid with their average wait, what the line usually is at the current hour and its bars. Windows of 7 days and 4 weeks and pull to refresh. It opens from the Best time button of Wait times now; offline it shows the copy saved on the phone with the time it was saved and reloads by itself when the network returns |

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
| 8 | Camilo Linares | Type 3 | *What percentage of restaurant page visits include an interaction with the comments each month?* The value proposition promises experiences from other students, and this BQ checks whether students actually use them before choosing. A visit is the `restaurant_detail` event the app already sent; an interaction is opening All reviews, sorting, filtering by stars, searching or marking a review as Helpful. The app sends `review_interaction` with the id `rvi-<visit eventId>-<action>`, once per action and visit, so a visit counts only once and no new columns were needed. The backend reports, per month, the page visits, the visits with an interaction, the percentage and the split by action, with 0 in months without data and a platform filter. It is in the team dashboard. |
| 15 | Gabriela Perdomo (Flutter view; the endpoint `GET /api/v1/analytics/best-time-to-go` was made by Tomas Diaz for the Kotlin app) | Type 2 | *At what time of the day is the reported waiting time at each restaurant the shortest?* Wait times now (BQ4) tells how long the line is right now; this one lets the student plan when to go, around their classes, using the same reports. It answers the "available time" part of the value proposition |

### c. Eventual connectivity strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Network first with local fallback | `compare_loader.dart` | Without network each side of Compare comes from the page saved in SQLite (`spot_details`) and the waits from the last BQ4 list saved, with "Offline · pages saved at HH:mm" | Esteban Alvarado |
| Graceful degradation per side | `compare_loader.dart`, `compare_screen.dart` | If one place was never opened, its column says it isn't saved and the other still shows; with nothing saved the screen explains it loads by itself when back online | Esteban Alvarado |
| Telling network errors apart from server errors | `compare_loader.dart` (`isNetworkError`) | A server error shows "Couldn't load this comparison." with Retry and never old data, so a real failure isn't hidden | Esteban Alvarado |
| Automatic retry on reconnection | Connectivity stream in `compare_screen.dart` with `retryAfterReconnect` | Compare reloads by itself at 1, 3 and 6 s; a reload that is still offline doesn't change what the student sees | Esteban Alvarado |
| Offline first | `compare_picker_sheet.dart` | The picker and "Recent comparisons" only use the catalog and SQLite on the phone | Esteban Alvarado |
| Store and forward | BQ9 events through `telemetry_queue.dart` (file); candidates in SQLite | A visit detected offline is sent when the network returns, and a recommendation opened before closing the app can still become a visit | Esteban Alvarado |
| Network first with local fallback | `all_reviews_loader.dart`, `all_reviews_screen.dart` | Without network All reviews shows the pages saved in Hive with "Offline · reviews from HH:mm", and sort, stars and search work on that copy; with nothing saved it explains it loads when back online | Camilo Linares |
| Telling network errors apart from server errors | `all_reviews_loader.dart` | A server error shows "CampusBites couldn't load the reviews right now." with Retry and never the saved copy, so a real failure isn't hidden | Camilo Linares |
| Store and forward | `helpful_queue.dart` (toggle at line 64, flush at line 74) | A Helpful vote offline stays marked as pending and is sent when the network returns, one at a time; a 4xx drops it and a 5xx keeps it. The backend answers 204 to a repeated vote, so sending it again is safe | Camilo Linares |
| Cache, then network, then local copy | `best_time_loader.dart` | Without network Best time to go shows the last report of that window saved in SQLite, with "Offline · saved at HH:MM"; an average of days of reports is still useful hours later | Gabriela Perdomo |
| Telling network errors apart from server errors | `best_time_loader.dart` (`isNetworkError`) | A server error shows its own message and Try again, never the old copy, so a real failure isn't hidden | Gabriela Perdomo |
| Automatic reload on reconnection | Connectivity stream in `best_time_screen.dart` | If the screen is showing the saved copy or the offline message, it asks the backend again by itself when the network returns; online it does nothing, so it doesn't reload while the student reads | Gabriela Perdomo |

### d. Local storage strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, sqflite | `campus_bites.db` version 3, table `comparisons` (`comparison_history.dart`) | Recent comparisons are ordered by date and trimmed to 10 with one SQL statement, inside the same transaction as the insert. The same pair in either order is one row (`pair_id`) | Esteban Alvarado |
| Relational database, sqflite | Table `recommendation_candidates` (`recommendation_visit_tracker.dart`) | Candidates must survive closing the app (the student opens a recommendation, closes CampusBites and walks there) and are deleted by age with a query | Esteban Alvarado |
| Explicit migration | `local_database.dart`, `onUpgrade` from 2 to 3 | Phones with Sprint 3 keep their saved picks, pages and BQ6 ranking instead of starting over | Esteban Alvarado |
| Key-value, Hive | Box `review_pages` (`reviews_local_store.dart`) | Each page is saved with the user's votes and `savedAt`, so the offline copy says how old it is | Camilo Linares |
| Key-value, Hive | Box `helpful_pending` (`reviews_local_store.dart`) | reviewId → state the student wants; voting and unvoting offline keeps only the last state, so only one request is sent. Both boxes are cleared on sign out (`main.dart`) | Camilo Linares |
| Relational database, sqflite | `wait_times.db` version 2, tables `best_time_reports`, `best_time_spots`, `best_time_hours` (`wait_times_store.dart`) | It is the same data as the wait times (reports) summarized by hour, and it is relational: a window has restaurants and each restaurant has hours. Each window is replaced in one transaction with a batch, so the copy is never half old and half new | Gabriela Perdomo |
| Explicit migration | `wait_times_store.dart`, `onUpgrade` from 1 to 2 | Phones with Sprint 3 keep their wait times and pending reports; only the new tables are created | Gabriela Perdomo |

### e. Multi-threading strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Parallel futures (`Future.wait` over a record) | `CompareLoader.load()` | The two pages and the wait times are three independent requests; they run at the same time, so Compare waits for the slowest one instead of the sum | Esteban Alvarado |
| Isolate | `Isolate.run(buildSpotComparison)` in `compare_loader.dart` | The table is built from two full pages (with reviews) off the UI thread, so opening Compare never stutters | Esteban Alvarado |
| Future with handler | `.catchError()` when saving pages, waits and the comparison | Disk writes are fire-and-forget; the screen never waits for them | Esteban Alvarado |
| Single flight (shared Future) | `RecommendationVisitTracker.checkForVisits()` | Opening the app, coming back to it and the 2 minute timer can ask together; they share one GPS read and a visit is never sent twice | Esteban Alvarado |
| Timer | `startWatching()` / `stopWatching()` in `recommendation_visit_tracker.dart` | Checks every 2 minutes only while the app is in the foreground and there are candidates | Esteban Alvarado |
| Parallel futures (`Future.wait`) | `all_reviews_loader.dart` | The page of reviews and the user's Helpful votes are two independent requests; they run at the same time | Camilo Linares |
| Isolate | `Isolate.run(parseReviewPage)` in `reviews_service.dart` | The page is decoded and its text prepared for search off the UI thread, so the list never stutters when a page arrives | Camilo Linares |
| Stream | `helpful_queue.dart` | The view listens to the pending votes through a stream, and only one send runs at a time, so a vote is never sent twice | Camilo Linares |
| Isolate | `Isolate.run(parseBestTimeReport)` in `best_time_service.dart` | The answer has every restaurant with up to 24 hours plus the campus hours; it is decoded off the UI thread so the spinner keeps moving. It is a top-level function so the isolate only gets the bytes | Gabriela Perdomo |
| async/await | `BestTimeLoader.load()` | Cache, network and SQLite are read one after the other without blocking the UI thread | Gabriela Perdomo |
| Future with handler | `.catchError()` when saving the report in SQLite | The screen shows the report right away; if the write fails only the offline copy is lost | Gabriela Perdomo |

### f. Caching strategies

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache of restaurant pages | `CompareLoader`, reusing `lru_cache.dart`, capacity 6, TTL 5 min | A student compares A with B, then A with C, and goes back to a page: none of those asks for the same page again. 6 covers three comparisons; 5 minutes keeps ratings fresh | Esteban Alvarado |
| LRU cache of wait times | `CompareLoader`, capacity 1, TTL 2 min | The BQ4 list is the same for every comparison; 2 minutes because waits change fast | Esteban Alvarado |
| LRU cache of review pages | `all_reviews_loader.dart`, capacity 12, TTL 2 min, key (spot, sort, stars, search, page) | A student changes the sort or the stars and goes back: the same page isn't asked for again. 2 minutes so new reviews and Helpful counts show up soon | Camilo Linares |
| LRU cache of the best time report | `BestTimeLoader`, reusing `lru_cache.dart`, capacity 2, TTL 10 min, key = window in days | The screen offers only two windows, so both fit and switching between the chips never asks the backend again. It is an average of days of reports, so 10 minutes old is still a good answer (Wait times now has no cache because it shows the last report) | Gabriela Perdomo |
| Memoization of the feed and its cards | `for_you_screen.dart` (micro-optimization) | The feed and its `SpotCard` objects are kept in memory with the inputs they came from and reused while those inputs are the same | Gabriela Perdomo |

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

- Sprint 3 corrections, not part of Sprint 4 (listed in section 1): offline first favorites with Hive, restaurant photos with the image cache and login offline messages — front-flutter #28, #29, #30, #31
- Implement the new view "All reviews" with pagination, LRU cache, offline copy in Hive and Helpful offline (all_reviews_screen.dart, all_reviews_loader.dart, reviews_service.dart, reviews_local_store.dart, helpful_queue.dart) in Flutter app — front-flutter #38, #40
- Implement BQ8 review interactions event (review_interactions.dart, telemetry_event.dart) in Flutter app — front-flutter #40
- Implement BQ8 endpoint and dashboard card, paginated reviews and idempotent Helpful votes (analytics.py, analytics_service.py, reviews_repository.py, spots.py, db.py, dashboard.html, seed_dashboard.py) in Backend — BACKEND #43, #44, #51
- Micro-optimization of the restaurant page and the HomeShell with profiling before and after (place_detail_screen.dart, home_shell.dart, place_detail_perf_test.dart, home_shell_perf_test.dart, count_rebuilds.py) in Flutter app — front-flutter #39
- Pull requests: front-flutter #40 · BACKEND #51
- Reviewed in writing and merged PR #37 of Esteban Alvarado (front-flutter)

### Gabriela Perdomo

- Sprint 3 corrections, not part of Sprint 4 (listed in section 1): reviews, wait times, preferences, profile and password without internet in Flutter app — front-flutter #26
- Implement the new view "Best time to go" with LRU cache, isolate and offline copy in SQLite (best_time_screen.dart, best_time_loader.dart, best_time_service.dart, best_time.dart, wait_times_store.dart, wait_times_screen.dart, home_shell.dart) and its tests (g_best_time_test.dart) in Flutter app — front-flutter #41
- Micro-optimization of the For You search with profiling before and after on a real phone (for_you_screen.dart, for_you_search_perf_test.dart, profiling.py, g_for_you_memo_test.dart) in Flutter app — front-flutter #41
- Demo wait reports on startup so Best time to go has data on Render (demo_seed.py, config.py, main.py, test_demo_seed.py) in Backend — BACKEND #__
- Backend deployed on Render and Flutter APK distributed with Firebase App Distribution
- Pull requests: front-flutter #41 · BACKEND #53