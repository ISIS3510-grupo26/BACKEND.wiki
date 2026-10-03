## 1. Business Questions (BQs) Implemented [0 individual points]

| # | Type | Business Question |
|---|---|---|
| 1 | Type 1 | What is the percentage of restaurant page loads that take more than 3 seconds? By device and OS |
| 2 | Type 1 | What is the percentage of failed requests when loading the restaurant's information? |
| 3 | Type 2 | What are the nearest restaurants with the highest average rating that the user hasn't tried yet? |
| 4 | Type 2 | What is the last reported waiting time for each restaurant? |
| 5 | Type 2 | Which restaurants in the user's favorite list are open now and within a 15 minute walk? |
| 6 | Type 2 | Which restaurants have the lowest waiting times and highest compatibility with the user's preferences? |
| 7 | Type 3 | How many active users add one or more restaurants to their favorites each month? |
| 8 | Type 3 | What percentage of restaurant page visits include an interaction with the comments each month? |
| 9 | Type 3 | What is the rate of users that visit restaurants based on the app's compatibility recommendations each month? |
| 10 | Type 3 | What percentage of users use the restaurant rating feature when looking at a restaurant's page? |
| 11 | Type 4 | Which restaurants receive the highest number of page views and searches during each hour? |
| 12 | Type 4 | Which days of the week have the highest number of restaurant searches? |
| 13 | Type * | How does the number of app crashes during the restaurant review submission affect the number of reviews successfully published, and what changes should be prioritized? |
| 14 | Type * | How many times does the app display the restaurant's location incorrectly on the map or not at all, and should the map feature be improved or changed based on this? |

**Implemented this sprint (1 per member, 6 total):**

| # | BQ # (from table above) | Implemented by | Type | Rationale |
|---|---|---|---|---|
| 1 | 1 y 2 | Tomas Diaz | 1 | BQ1 muestra si la asincronía y los endpoints livianos funcionan, y BQ2 si los timeouts, reintentos y respaldo offline son suficientes. |
| 2 | 11 | Lucas Galindo | 4 | This BQ helps understand which are rush hours so we can offer ad spots to restaurants |
| 3 | 3 | Esteban Alvarado | 2 | The Taste Map was static. This BQ turns it into a real feature: it uses the phone's GPS and the user's review history to show nearby, well rated places the student has not tried yet, which is the discovery problem found in the interviews. |
| 4 | 5/7 | Camilo Linares | 2/3 | BQ5 validates that the favorites filter, GPS, and opening hours work end-to-end, and BQ7 validates that authentication plus telemetry correctly capture distinct users adopting the favorites feature month over month.|
| 5 | 12 | Alejandro Vides | 4 | Counts restaurant selections made from search results by weekday over a 28-day window, helping identify recurring high-demand days using the app’s existing timestamped search telemetry. |
| 6 | 10 | Gabriela Perdomo | 3 | Ratings were hardcoded and there was no way to publish one. This BQ measures, per month, how many users who open a restaurant page actually rate it, which tells us if students trust the community rating enough to contribute to it (the trust problem from the interviews). Views come from the `restaurant_detail` telemetry and ratings from the reviews table, so only reviews that were really saved are counted. |

---

## 2. Analytics Pipeline [5 individual points]

**Diagram:** [...]

**Rationale:**
[...]

---

## 3. Architectural Design [15 individual points]

### a. Architecture — overall system structure and components

**Diagram:** [...]

**Rationale:**
[...]

### b. Architecture design — component interaction and communication

**Diagram:** [...]

**Rationale:**
[...]

### c. Design patterns and tactics

| Pattern / Tactic | Where it's applied | Responsible member | Rationale |
|---|---|---|---|
| Layered architecture (architectural) | Backend: `routers/` → `services/` → `repositories/` → SQLite | Tomas Diaz | Each layer has one job: HTTP, business rules or data access. New BQs are added as a router plus a service without touching the database code. |
| Tactic: performance, asynchronous processing | Kotlin: `TelemetriaCargas` queues events and sends them in batches on `Dispatchers.IO` | Tomas Diaz | Measuring page loads for BQ1 and BQ2 must never block the UI or slow down the load being measured. |
| MVVM (architectural) | Kotlin: `CampusBitesViewModel` holds `EstadoPopularidad`; `PantallaParaTi` and `PantallaPopularidad` only render it | Lucas Galindo | Screens do not know where data comes from, and the hourly ranking of BQ11 survives recompositions. |
| Layered architecture (architectural) | Backend: `auth.py`, `users.py`, `FavoritesService`, `FavoritesRepository`. Flutter: `screens/` → `services/` → `repositories/` | Camilo Linares | Built auth and the favorites/BQ5/BQ7 pieces inside the existing layering instead of a separate structure. |
| Decorator (design) | Flutter: `AuthClient` wraps `http.Client` and adds the Bearer token | Camilo Linares | Every repository gets authentication without changing its own code, and a 401 signs the user out in one place. |
| Unit of Work (design) | Backend: `app/unit_of_work.py` used by `ReviewsService` | Gabriela Perdomo | Publishing a review and updating the spot's rating happen in one transaction; if one fails, both roll back. |
| Layered architecture (architectural) | Backend: `routers/spots.py` → `ReviewsService` → `ReviewsRepository` / `SpotsRepository`. Flutter: `PlaceDetailScreen` / `WriteReviewScreen` → `SpotsRepository` → API | Gabriela Perdomo | Added reviews, BQ10 and change password as full vertical slices following the same layers, so the screens never call HTTP directly and the routers never touch SQL. |
| Tactic: security, session revocation | Backend: `token_version` in `users` and the `ver` claim in the JWT (`AuthService.change_password`) | Gabriela Perdomo | A JWT is valid until it expires (7 days). Changing the password increments the version, so tokens from other devices stop working immediately. The current password is required even with a valid token. |
| Tactic: data integrity, concurrency control | Backend: `UnitOfWork` opens the transaction with `BEGIN IMMEDIATE` | Gabriela Perdomo | If two students rate the same restaurant at the same time, the second one waits and computes the average over the updated value, so no rating is lost. |
| Repository (design pattern) | Kotlin: BusquedasPorDiaRepository calls CampusBitesApi.busquedasPorDia() and maps the response for the weekday-search screen | Alejandro Vides | The repository separates the screen from HTTP requests and response mapping, so the UI consumes app data without handling the API directly. |

---

## 4. List of Implemented Features [0 individual points]

| # | Feature | Responsible member(s) | App ( Android / Backend) |
|---|---|---|---|
| 1 | Hourly analytics endpoint for BQ11, aggregates page views and searches per restaurant by local hour | Lucas Galindo | Backend |
| 2 | "Popular by hour" screen, full 24-hour ranking with views vs searches breakdown and navigation to each restaurant | Lucas Galindo | Kotlin |
| 3 | Nearby untried picks endpoint for BQ3, filters reviewed places and ranks by rating and distance | Esteban Alvarado | Backend |
| 4 | Live Taste Map with OpenStreetMap, user GPS location, pins for the top 5 untried picks and a summary card on tap. Uses sensor, is context aware, smart, answers a Type 2 BQ and uses an external service | Esteban Alvarado | Flutter |
| 5 | Authentication (signup, login, JWT) with favorites sync (save/remove persisted to the server) | Camilo Linares | Backend + Flutter |
| 6 | Nearby open favorites for BQ5 (GPS + opening hours) and the telemetry queue feeding monthly active favoriters for BQ7 | Camilo Linares | Backend + Flutter |
| 7 | Page-load telemetry ingestion and analytics endpoints for BQ1 and BQ2: % of restaurant page loads over 3 s by device and OS, and % of failed requests when loading a restaurant's information | Tomas Diaz |Backend|
| 8 | Restaurant catalog and detail loaded from the backend, with each page load timed and sent as telemetry in the background, a loading state, error with Retry, and an offline fallback catalog | Tomas Diaz | Kotlin |
| 9 | BQ12 weekday search analytics endpoint and weekday chart on the existing “Popular by hour” screen, including loading, empty, and retry states | Alejandro Vides | Backend + Kotlin |
| 10 | BQ12 weekday-search screen: displays restaurant search counts grouped by day of the week using the analytics endpoint | Alejandro Vides | Kotlin |
| 11 | Reviews endpoint (one per user per spot, rating updated in the same transaction) and BQ10 analytics endpoint (% of restaurant page viewers who rate, per month, filterable by app) | Gabriela Perdomo | Backend |
| 12 | Change password: requires the current password, returns a new token and signs out the other sessions | Gabriela Perdomo | Backend + Flutter |
| 13 | Restaurant page loaded from the backend (it was static and not reachable): opens from For You, Saved and the Taste Map, shows real reviews, loading and Retry states, and sends each load as `restaurant_detail` telemetry (feeds BQ10, and BQ1/BQ2 now also get Flutter data) | Gabriela Perdomo | Flutter |
| 14 | Write review screen (1–5 stars, optional comment) connected to the backend | Gabriela Perdomo | Flutter |