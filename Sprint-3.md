## 0. Ethics Video
[![Sprint 3 Ethics Video](https://github.com/user-attachments/assets/3101ee74-76a5-42f8-8606-8fc2016d89c6)](https://youtu.be/BCIzMUpmBAw)

## 1. Changes from Sprint 2

| # | Change | Why | Responsible | App |
|---|---|---|---|---|
| 1 | The taste profile and the favorites are now saved on the phone with DataStore | Before they lived in Compose state and in the ViewModel, so closing the app erased what the student had chosen | Lucas Galindo | Kotlin |
| 2 | The hourly popularity cache (BQ11) went from a HashMap to an LruCache | The HashMap never released anything: every hour the app stayed open left an expired entry in memory | Lucas Galindo | Kotlin |
| 3 | Fixed the favorite heart and the reviews that disappeared from the restaurant page | Both were bugs found after Sprint 2 | Tomas Diaz | Kotlin |
| 4 | The telemetry queue went from memory to a file on the phone | Before, pending events lived in memory, so closing the app lost every event that hadn't been sent | Camilo Linares | Flutter |
| 5 | The Taste Map and Place Detail use saved data only when there is no network | Before, a server error also showed the saved data, as if the student were offline, hiding the real failure | Camilo Linares | Flutter |
| 6 | The heart on the restaurant page and the Saved screen now use the student's real favorites from the server | The heart was a local variable of the screen: it started empty even if the place was saved, and it never called the server. Saved started with sample data (`sampleSpots`), showing favorites that weren't the student's | Camilo Linares | Flutter |
| 7 | Dietary Preferences and Taste Profile are saved on the phone | "Save preferences" only closed the screen, so opening it again showed the default values, without even closing the app | Camilo Linares | Flutter |
| 8 | `PUT /users/{id}/preferences` now saves the preferences in the backend | The endpoint answered 200 but never wrote to the database, so the compatibility % never changed with the profile. Found because 5 tests of `test_matches.py` failed | Gabriela Perdomo | Backend |
| 9 | Removed the Notifications button from Profile | It did nothing when tapped, so it promised a feature the app doesn't have | Gabriela Perdomo | Flutter |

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
| 8 | The student opens For You without internet, after having used it before | "Best for you right now" shows the last saved ranking with the banner "Offline · data from HH:mm". It doesn't show "reported X min ago", because that age is no longer exact once the data comes from the phone | Last good response: SQLite | Camilo Linares |
| 9 | The student opens For You without internet for the first time | "Best for you right now" shows "Offline · your best picks show up when you're back online" with a Retry button | Graceful degradation | Camilo Linares |
| 10 | There is internet but the server fails | "Best for you right now" shows "Couldn't load your best picks right now." with Retry. It doesn't fall back to the saved data, because the student isn't offline, and showing old data would hide a real failure | Telling network errors apart from server errors | Camilo Linares |
| 11 | The student changes their Taste Profile or Dietary Preferences | "Best for you right now" reloads by itself with the new profile | Cache keyed by taste profile | Camilo Linares |
| 12 | The connection comes back | "Best for you right now" and "Popular right now" reload by themselves, and the telemetry queue sends everything pending. The student doesn't need to press anything | Connectivity stream with automatic retry | Camilo Linares |
| 13 | The student opens For You without internet, after having used "Popular right now" before | "Popular right now" shows the last saved ranking with the banner "Offline · data from HH:mm", and the "By hour" link is hidden | Last good response: shared_preferences | Camilo Linares |
| 14 | The student opens For You without internet, with no popularity data saved | "Popular right now" shows "Offline · popular spots show up when you're back online" with a Retry button. The "By hour" link is hidden here too | Graceful degradation | Camilo Linares |
| 15 | There is internet but the popularity server fails | "Popular right now" shows "Couldn't load what's popular right now." with Retry, without using the saved data | Telling network errors apart from server errors | Camilo Linares |
| 16 | The student searches without internet | Search works over the catalog bundled with the app (`spots_data.dart`). When the student opens a restaurant from the results, the `search` event goes into the persistent queue and is sent later | Offline first | Camilo Linares |
| 17 | Events are created without internet, or the app is closed before sending them | Events are saved in a local file and sent when the connection returns (stream), when the app opens again, or by a 15 s timer as a backup. There are no duplicates: each event keeps its `eventId` and the backend ignores repeated ones (`event_id` is UNIQUE) | Store and forward + connectivity stream | Camilo Linares |
| 18 | The network drops while the student is entering or on the "By hour" screen | If there is no network on the way in, the screen shows "Couldn't load the ranking. Check your connection." with Retry. If the ranking loaded and then the weekday query fails, only the card shows "Couldn't load weekday searches. Check your connection." with Retry. Without network For You hides the "By hour" link, so this only happens if the connection is lost on the way in or while there | Graceful degradation | Camilo Linares |
| 19 | The student opens Saved without internet | When the favorites can't be fetched from the server, the screen shows "Couldn't load your saved places. Check your connection and try again." with "Try again" | Graceful degradation | Camilo Linares |
| 20 | The student taps the heart without internet | The heart changes right away and goes back when the request fails, with the message "Couldn't update your saved places. Try again." | Graceful degradation (optimistic update with rollback) | Camilo Linares |
| 21 | The student edits Dietary Preferences or Taste Profile without internet | The changes are saved on the phone with shared_preferences, and the app shows "Saved on this phone, but your matches couldn't be updated. Save again when you're online." | Offline first (local) + graceful degradation (sync) | Camilo Linares |

**Rationale:** Most of what BQ6 needs is already on the phone: the taste profile never leaves it and the wait times from BQ4 are stored in Room. So instead of hiding the section when there is no signal, the app calculates the same ranking with the data it has and says how old it is. Reviews were the riskiest part, because before this sprint a review written offline lived in memory and was lost when the app closed. Now publishing never depends on the network: the review goes into a queue and WorkManager sends it later. **Flutter:** The signal on campus comes and goes, and BQ6 is meant for the short break between classes, when the student is walking and has no time to wait for a reload. So "Best for you right now" and "Popular right now" show the last ranking they saw along with how old it is, and reload by themselves when the connection returns. A server error is treated differently from having no network: the student isn't offline, so showing old data would hide a real problem. Telemetry events can't be lost because the analytics are calculated from them, so they're saved on disk first and the `eventId` makes resending safe.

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

**Rationale:** A wait time is only useful if it arrives, and the moment a student reports it is usually while standing in a line with bad signal. That's why reports are saved first and sent later, and why each one carries a `reportId`: if WorkManager retries, the backend ignores the copy. For reading, every screen tries the network first and falls back to the last copy it saved, so the app opens with data even underground or with mobile data [TODO: finish this sentence]


**BQ 13**

| # | Scenario | How the app behaves | Strategy | Responsible |
|---|---|---|---|---|
| 1 | The student is writing a review and loses the signal | A banner says "You're offline · your review stays saved here". The text and stars keep being saved on the phone, and the Publish button changes to "Waiting for connection…". When the signal comes back the button turns on by itself | Local draft (Hive) + connection aware button | Gabriela Perdomo |
| 2 | The student presses Publish and the request fails (no answer or timeout) | The review is not shown as published. The message says it couldn't be published and that the review is saved on the phone. The attempt is saved as a BQ13 `network` failure | Local draft (Hive), the student retries | Gabriela Perdomo |
| 3 | The app closes while the review is being sent (crash, OS kills it, student swipes it away) | When the student opens the place again the button says "Continue your review" and the screen restores the stars and text ("We kept the draft you started at HH:mm"). On that launch the app reports the attempt as a BQ13 `crash`. If the server had already saved it, publishing again returns 409 and the draft is cleaned | Attempt saved before the request + recovery on launch | Gabriela Perdomo |
| 4 | BQ13 events are created without internet, and the app is closed | The events stay in Hive and are sent when the app opens, after each attempt and when the connection comes back. They are deleted only after the backend answers 202 | Store and forward (Hive outbox) | Gabriela Perdomo |
| 5 | The student opens For You without internet | The feed keeps the compatibility % of the last time, with the banner "Offline · match % from HH:mm", instead of going back to the fixed catalog %. When the connection returns the % is asked again | Cached data (stale-while-revalidate) + reconnection | Gabriela Perdomo |

**Rationale:** A review takes a while to write, and students write them walking out of the restaurant, where the signal comes and goes. Losing a half written review is the main reason someone gives up on rating, so the text is always saved on the phone first. In Flutter we kept the decision of not publishing reviews offline (scenario 4 of BQ14): a review shown as published but not saved would lie to the student, so the app never says "published" until the backend answers 201. For BQ13, the crash itself is the moment the app can't send anything, so the attempt is written to disk before the request and checked the next time the app opens.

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
| 9 | "Best for you right now" section in For You: top 5 with rank, emoji, reported wait and the label "Matches your taste" when compatibility is 70 or more | Camilo Linares | Flutter |
| 10 | BQ6 personalized with the Taste Profile and Dietary Preferences ("Fast food" → "Artisan Burgers", "Good value" → "Budget-friendly", diets sent as they are) | Camilo Linares | Flutter |
| 11 | "Best for you right now" and "Popular right now" reload by themselves when the network returns | Camilo Linares | Flutter |
| 12 | Same card design for the two sections of For You | Camilo Linares | Flutter |
| 13 | "Popular right now" section in For You (Flutter version of Lucas's BQ11) | Camilo Linares | Flutter |
| 14 | "By hour" screen, with the "Restaurant searches by weekday" card (BQ12 in the backend) | Camilo Linares | Flutter |
| 15 | Search in For You, with the `search` event | Camilo Linares | Flutter |
| 16 | Persistent telemetry queue saved in a file | Camilo Linares | Flutter |
| 17 | Directions and share buttons on the restaurant page | Camilo Linares | Flutter |
| 18 | Fixes listed in section 1 (changes 5–7), Sprint 2 correction | Camilo Linares | Flutter |
| 19 | Sign in, favorites sync, BQ5 (nearby favorites) and BQ7 (Sprint 2) | Camilo Linares | Flutter |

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

**BQ 13**

| # | Feature | Responsible | App |
|---|---|---|---|
| 1 | BQ13 endpoint `GET /analytics/review-crashes`: attempts, crashes, reviews lost to crashes, crash impact % and the changes to prioritize, with tests | Gabriela Perdomo | Backend |
| 2 | BQ13 card in the team dashboard | Gabriela Perdomo | Backend |
| 3 | Review attempts tracked: every attempt sends a `review_submit` event and crashes are detected on the next launch | Gabriela Perdomo | Flutter |
| 4 | Review drafts saved on the phone while typing, restored when coming back ("Continue your review") | Gabriela Perdomo | Flutter |
| 5 | Offline aware Write review screen: banner and Publish button that waits for the connection | Gabriela Perdomo | Flutter |
| 6 | Compatibility % available offline with automatic refresh | Gabriela Perdomo | Flutter |
| 7 | Shake to decide, weather aware feed, BQ4 wait times screen and the compatibility % (Sprint 2) | Gabriela Perdomo | Flutter + Backend |
| 8 | Fixes listed in section 1 | Gabriela Perdomo | Backend + Flutter |


## 3b. Business questions

**BQ 14**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 14 | Esteban Alvarado | Type * | The Taste Map depends on GPS, the network and an external map service, so it can fail in ways the team never sees. BQ14 counts every map load, how many showed places wrong or not at all, and why, and recommends whether the map must be improved. It is shown in the team dashboard. |

**BQ 6**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 6 | Lucas Galindo (Kotlin) | Type 2 | Students have a short break between classes, so the best place is the one they like that won't make them wait 30 minutes. BQ6 mixes the last reported wait (BQ4) with how well each place matches the student's taste profile. The match is calculated on the phone because preferences like vegan or halal can reveal personal beliefs, so the backend only sends wait times. |
| 6 | Camilo Linares (Flutter) | Type 2 | Which restaurants have the lowest waiting times and highest compatibility with the user's preferences? Students have a short break between classes, so the best place is one they like that won't make them wait. The data comes from the analytics engine (`GET /recommendations/best-for-you`): the BQ4 wait reports from the last 2 hours plus the catalog, and it's already in the team dashboard. The score is 50% wait time and 50% compatibility (cuisine 50, vegetarian/vegan diet 30, budget 20). The app shows the top 5 in the "Best for you right now" section. |

**BQ 4**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 4 | Tomas Diaz | Type 2 | The length of the line decides where a student eats more often than the menu does. BQ4 shows the last wait time reported by other students for each restaurant, so they know before walking there. It's also the data BQ6 needs to rank places by wait. |

**BQ 13**

| BQ # | Implemented by | Type | Rationale |
|---|---|---|---|
| 13 | Gabriela Perdomo | Type * | Reviews are what makes the ratings trustworthy (BQ10), so a review lost while being sent is a lost contribution that the team never sees. BQ13 counts every attempt to publish, how many ended with the app closing, and crosses them with the `reviews` table (the server is the source of truth) to know how many of those reviews were really lost. It answers how crashes affect the published reviews (`crashImpactPercentage`) and which change to make first (`priorities`, from the most to the least frequent failure). It is in the team dashboard. |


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
| Last good response | `best_for_you_loader.dart` (SQLite) | "Best for you right now" shows the last ranking with the time it was saved instead of an error. | Camilo Linares |
| Telling network errors apart from server errors | `best_for_you_loader.dart` | Saved picks are shown only when there really is no network; a server error shows its own message with Retry. | Camilo Linares |
| Automatic retry with a stream | `for_you_screen.dart` | "Best for you right now" and "Popular right now" reload as soon as the connection returns, without the student pressing Retry. | Camilo Linares |
| Last good response | `popularity_loader.dart`, `popularity_prefs.dart` | "Popular right now" shows the last ranking with the time it was saved instead of an error. | Camilo Linares |
| Telling network errors apart from server errors | `api_exception.dart` (`isNetworkError`), used by `popularity_loader.dart`, `taste_map_loader.dart` and `place_detail_loader.dart` | Saved data is shown only when there really is no network; a server error shows its own message with Retry. | Camilo Linares |
| Store and forward | `telemetry_store.dart`, `telemetry_queue.dart` | Events created offline or right before the app closes are not lost. | Camilo Linares |
| Automatic retry with a stream | `telemetry_queue.dart` | The queue sends what's pending as soon as the connection returns, without the student doing anything. | Camilo Linares |
| Offline first | Search, `profile_prefs.dart` | Search and the student's preferences don't need the network, so they work the same with or without signal. | Camilo Linares |
| Graceful degradation | Saved, the heart, "By hour" | Actions that really need the network say so clearly instead of showing wrong data. | Camilo Linares |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Network first with local fallback | `SpotsRepository.kt` | Catalog and detail always try the network and save every good answer in Room; without network they show that copy, or the bundled catalog on a first launch. | Tomas Diaz |
| Store and forward with WorkManager | `TiemposEsperaRepository.kt`, `EnvioPendientes.kt`, `SyncWorker.kt` | Wait reports and telemetry created offline aren't lost. The `reportId` makes retries safe. | Tomas Diaz |
| Connectivity monitoring with automatic retry | `EstadoRed.kt` | The app reloads and sends pending data as soon as the network comes back. | Tomas Diaz |
| Last result saved | `RecomendacionesRepository.kt` | "Picks near you" shows the last picks with their age. | Tomas Diaz |
| Graceful degradation | Sign in and "Picks near you" | Actions that really need the network say so clearly and the rest of the app keeps working. | Tomas Diaz |

**BQ 13**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Local draft | `write_review_screen.dart`, `hive_store.dart` (box `review_drafts`) | The review survives losing the signal, a failed send and the app closing. | Gabriela Perdomo |
| Connection aware action | Connectivity stream in `write_review_screen.dart` | The student can keep writing offline, the button only waits, and it turns on by itself when the signal returns. | Gabriela Perdomo |
| Store and forward with confirmation | `review_event_outbox.dart` (box `review_events`) | BQ13 events are deleted only after a 202, so a crash or closing the app doesn't lose them. They live in Hive next to the attempts (not in the shared telemetry queue) so crash detection can check if an attempt already has its event, and only the current user's events are sent. | Gabriela Perdomo |
| Cached data with reconnection | `match_scores_cache.dart`, `home_shell.dart` | For You keeps the student's compatibility % offline and updates it when the connection comes back. | Gabriela Perdomo |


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
| Relational database, sqflite | `local_database.dart`: table `best_for_you_spots`, one row per restaurant | The ranking is replaced as a whole in one transaction, so offline the student never sees half of two different rankings. The database goes to version 2 with an explicit migration (`onUpgrade`) that keeps Esteban's tables. | Camilo Linares |
| Preferences, shared_preferences | `popularity_prefs.dart`: the last ranking and the time it was saved | One small value read as a whole only when there is no network; a table would be too much. | Camilo Linares |
| Preferences, shared_preferences | `profile_prefs.dart`: one JSON entry per screen (`profile.dietary`, `profile.taste`) | Each screen reads its entry when it opens, and saving is a single write. A table would be too much. | Camilo Linares |
| Local file | `telemetry_queue.jsonl`: one JSON event per line | Adding an event appends one line instead of rewriting the whole list, as shared_preferences would on every event. The file is rewritten only when the backend answers 202 or 4xx, or when it passes 500 events (the oldest are dropped). It's written to a `.tmp` file and renamed over the old one, so a crash halfway leaves the previous queue intact, and corrupted lines are skipped when reading. | Camilo Linares |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Relational database, Room | `campusbites.db`, tables `sitios_guardados`, `detalles_guardados`, `tiempos_espera`, `eventos_pendientes` and `reportes_espera_pendientes` (`Entidades.kt`, `Daos.kt`, `CampusDb.kt`) | Structured data that's queried and replaced by restaurant, plus the queues of pending events and reports. | Tomas Diaz |
| Preferences, DataStore | `SesionLocal.kt` (`"sesion"`) | The session is four loose values read when the app opens. | Tomas Diaz |
| Local file | `recomendaciones_cercanas.json` in `RecomendacionesRepository.kt` | The last "Picks near you" answer for the user, used only offline. | Tomas Diaz |

**BQ 13**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Key-value NoSQL database, Hive | `hive_store.dart`: boxes `review_drafts` (key: spot id), `review_attempts` (key: attempt id), `review_events` (key: event id) and `match_scores` (key: user id) | Every record is a small document read by one key, without relations or queries, so a table schema would only add migrations. Once a box is opened it stays in memory, so the draft is read without `await` and appears instantly. It is also a different store from the SQLite, preferences and files the team already uses in Flutter. | Gabriela Perdomo |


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
| async/await | `BestForYouLoader.load()` | The loading steps read in order: cache, network, saved copy. | Camilo Linares |
| Future with handler | `.then().catchError()` when saving the BQ6 ranking to SQLite | The write is fire-and-forget: the UI never waits for it and a failed write doesn't break the section. | Camilo Linares |
| Stream | `Connectivity().onConnectivityChanged` in `for_you_screen.dart` | For You reacts the moment the connection returns and reloads both sections. BQ6 doesn't use an isolate because the answer is only 5 entries; the isolate is used for Popular and "By hour". | Camilo Linares |
| Isolate | `Isolate.run(parsePopularityReport)` in `popularity_service.dart`, for the current hour and for "By hour" | JSON parsing runs off the UI thread, so For You doesn't freeze. | Camilo Linares |
| Future with handler | `.catchError()` in `popularity_loader.dart` and the telemetry queue; `.then().catchError()` in `home_shell.dart` | Disk writes are fire-and-forget: the UI never waits for them and a failed write doesn't break the screen. Sends use async with try/catch. | Camilo Linares |
| FutureBuilder | "Restaurant searches by weekday" card in `popular_by_hour_screen.dart` | The card shows loading, data or error directly from the state of the Future; Retry creates a new Future. | Camilo Linares |
| async/await | `PopularityLoader.load()` | The loading steps read in order: cache, network, saved copy. | Camilo Linares |
| Stream | `TelemetryQueue` | The queue reacts the moment the connection changes and sends what's pending. | Camilo Linares |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Application scope | `CoroutineScope(SupervisorJob() + Dispatchers.IO)` in `Contenedor.kt` | Work that must outlive a screen, like sending pending data, runs here. One failure doesn't cancel the rest. | Tomas Diaz |
| Dispatchers.Default | JSON to model mapping in `SpotsRepository.kt` | Converting the catalog is CPU work, so it stays off the main thread. | Tomas Diaz |
| async + Mutex | `EnvioPendientes.kt` | Events and reports are sent in parallel. The Mutex makes the second caller wait if the app and WorkManager start syncing at the same time, so the same batch isn't sent twice. | Tomas Diaz |
| CoroutineWorker | `SyncWorker.kt` | WorkManager runs the sync when the system detects network, even after the phone restarts. | Tomas Diaz |
| StateFlow | `EstadoRed.kt` | Screens react the moment the connection changes. | Tomas Diaz |

**BQ 13**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Future.wait | `HiveStore.open()` | The four boxes are independent files, so they are opened at the same time instead of one after the other, which makes the app start faster. | Gabriela Perdomo |
| Single flight (shared Future) | `ReviewEventOutbox.flush()` and `MatchScoresCache._fetch()` | Several calls can arrive together (app opens and the connection returns). They all wait on the same request instead of sending the same events twice or asking for the same % twice. | Gabriela Perdomo |
| Debounce with Timer | `_saveSoon()` in `write_review_screen.dart` | The draft is written 500 ms after the student stops typing, not on every key, so the UI never waits for the disk. | Gabriela Perdomo |
| async* Stream | `MatchScoresCache.load()` | One call gives two values over time: the saved % right away and then the new one, and the feed is redrawn with each. | Gabriela Perdomo |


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
| LRU cache | `BestForYouLoader`, reusing Esteban's `lru_cache.dart` | Key = taste profile, capacity 4, TTL 2 minutes. The ranking depends on the profile, so changing it can't reuse an old answer, and 4 entries cover a student trying a few profiles and going back to one. The TTL is short because wait times change quickly: the ranking uses reports from the last 2 hours. | Camilo Linares |
| Design pattern: Service Adapter | `best_for_you_service.dart` | The screen never deals with the HTTP response; the adapter turns it into `best_for_you.dart` models, so a change in the endpoint only touches one file. | Camilo Linares |
| LRU cache | `PopularityLoader`, reusing Esteban's `lru_cache.dart` | Only "Popular right now" uses it; "By hour" always goes to the network. Key = hour of the day (0–23), TTL 5 minutes so the ranking stays fresh without asking the backend every time For You opens. Capacity 24 because there are only 24 possible keys, so the LRU never evicts anything useful and freshness is decided by the TTL. | Camilo Linares |

**BQ 4**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| LRU cache | `LruCache` of 20 restaurant details in `SpotsRepository.kt` | Reopening a restaurant during the same session doesn't read disk or parse JSON. Order: memory, then Room, then network. | Tomas Diaz |
| LRU cache | `LruCache` of 8 cells of about 110 m, valid for 3 minutes, in `RecomendacionesRepository.kt` | A student moves between a few spots on campus; coming back to one doesn't repeat the request. | Tomas Diaz |
| Map tile cache | osmdroid disk cache in `PantallaMapa.kt` | Areas of the campus already seen load without internet and the app makes fewer requests to OpenStreetMap. | Tomas Diaz |

**BQ 13**

| Strategy | Where | Why | Responsible |
|---|---|---|---|
| Stale-while-revalidate, two levels (memory + Hive) | `match_scores_cache.dart` | The feed shows the saved % at once and updates it when the answer arrives. Within 2 minutes it doesn't ask again (the % only changes when the profile changes or someone reviews). After editing preferences or writing a review it always asks again. It is not an LRU because there is only one list per student, nothing to evict. | Gabriela Perdomo |


## Contributions

### Esteban Alvarado

- Implement Service Adapter for the Taste Map (recommendations_service_adapter.dart) in Flutter app — front-flutter #12
- Implement LRU cache, cached map tiles, isolate parsing and futures with handlers (lru_cache.dart, cached_tile_provider.dart) in Flutter app — front-flutter #11
- Implement offline Taste Map and Place Detail with SQLite, preferences and automatic reconnection (local_database.dart, taste_map_screen.dart, place_detail_screen.dart) in Flutter app — front-flutter #10
- Implement BQ14 map display events with local file outbox (map_event_outbox.dart, telemetry_event.dart) in Flutter app — front-flutter #9
- Implement BQ14 endpoint and team dashboard (analytics.py, analytics_service.py, dashboard.html) in Backend — BACKEND #30
- Fix password length and Unicode bugs in authentication (auth_service.py, schemas.py) in Backend — BACKEND #31
- Align password rules and messages with the backend (password_rules.dart, login_screen.dart) in Flutter app — front-flutter #13
- Pull requests: front-flutter #14, #15 · BACKEND #32, #33
- Reviewed and approved PR #35 of Lucas Galindo (BACKEND)
- Reviewed and merged PR #34 of Tomas Diaz (BACKEND)
- Merged PR #21 of Gabriela Perdomo (front-flutter)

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

### Camilo Linares

- Implement "Popular right now" and the "By hour" screen with LRU cache (reusing lru_cache.dart), isolate parsing and offline fallback (popularity_service.dart, popularity_loader.dart, popularity_prefs.dart, popular_by_hour_screen.dart, hourly_ranking.dart, weekday_searches.dart, popularity_ranking.dart, popular_now_section.dart, api_exception.dart, taste_map_loader.dart, place_detail_loader.dart) in Flutter app — front-flutter #16
- Implement search, heart and Saved fixes, directions, share, and Dietary/Taste saved on the phone (for_you_screen.dart, spot.dart, spots_data.dart, telemetry_event.dart, favorites_controller.dart, saved_places_screen.dart, place_detail_screen.dart, home_shell.dart, food_preferences.dart, profile_prefs.dart, dietary_preferences_screen.dart, taste_profile_screen.dart) in Flutter app — front-flutter PR #20
- Implement persistent telemetry queue with a local file and connectivity stream (telemetry_store.dart, telemetry_queue.dart, home_shell.dart, map_event_outbox.dart) in Flutter app — front-flutter #17
- Implement sign in, favorites sync, BQ5 (nearby favorites) and BQ7, Sprint 2 (auth_session.dart, auth_repository.dart, auth_client.dart, token_store.dart, login_screen.dart, favorites_repository.dart, favorites_controller.dart, telemetry_queue.dart, telemetry_event.dart, location_service.dart, nearby_favorites_loader.dart) in Flutter app
- Pull requests: front-flutter #18, #20, #22, #24
- Reviewed and approved front-flutter #14 and #15 of Esteban Alvarado
- Merged front-flutter #8 of Gabriela
- Implement BQ6 "Best for you right now" with SQLite, LRU cache, Service Adapter and automatic reload (best_for_you.dart, best_for_you_service.dart, best_for_you_loader.dart, local_database.dart, best_for_you_section.dart, for_you_section.dart, retry_row.dart, for_you_screen.dart, home_shell.dart, best_for_you_test.dart) in Flutter app — front-flutter PR #24


### Gabriela Perdomo

- Implement BQ13 endpoint, dashboard card and tests (analytics.py, analytics_service.py, telemetry_repository.py, schemas.py, dashboard.html, test_review_crashes.py) in Backend — BACKEND #39
- Fix preferences not being saved (matches.py) in Backend — BACKEND #39
- Implement Hive local storage and BQ13 attempt tracking with crash detection (hive_store.dart, review_submitter.dart, main.dart, telemetry_event.dart) in Flutter app — front-flutter #25
- Implement BQ13 events store and forward (review_event_outbox.dart) in Flutter app — front-flutter #25
- Implement review drafts and offline aware Write review screen (write_review_screen.dart, place_detail_screen.dart) in Flutter app — front-flutter #25
- Implement stale-while-revalidate cache for the compatibility % (match_scores_cache.dart, home_shell.dart, for_you_screen.dart) in Flutter app — front-flutter #25
- Remove the Notifications button that did nothing (profile_screen.dart) in Flutter app — front-flutter #25
- Implement shake to decide, weather, BQ4 wait times screen and compatibility %, Sprint 2 (shake_detector.dart, weather_service.dart, wait_times_screen.dart, matches_repository.dart) in Flutter app — front-flutter #21
- Pull requests: front-flutter #21, #25 · BACKEND #37, #39
- Reviewed and approved PR #22 and merged PR #18, #20 and #24 of Camilo Linares (front-flutter)
