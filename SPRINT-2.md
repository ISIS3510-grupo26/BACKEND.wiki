## 0. Ethics Video

[![Sprint 2 Ethics Video](https://img.youtube.com/vi/0gRu1GjKj4U/maxresdefault.jpg)](https://youtu.be/0gRu1GjKj4U)
---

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
|15 | type 2 | At what time of the day is the reported waiting time at each restaurant the shortest?|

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

**Diagram:** 
```mermaid
flowchart TB
    subgraph ANDROID["Android / Kotlin"]
        EVENTS["Search and page-load events"] --> TELEMETRY["TelemetriaCargas"]
        TELEMETRY --> BATCH["Async batch sender"]
        SCREEN["Popular by hour / weekday chart"]
    end

    BATCH -->|"REST / JSON"| ROUTER["Analytics router"]
    SCREEN -->|"Analytics request"| ROUTER
    ROUTER --> SERVICE["Analytics service"]
    SERVICE --> REPO["Analytics repository"]
    REPO <-->|"Read / write"| DB[("SQLite")]
    SERVICE -->|"Aggregated BQ results"| ROUTER
    ROUTER -->|"JSON response"| SCREEN
```

**Rationale:**
Telemetry is queued and sent in batches asynchronously so it does not block the Android interface. The backend stores and reads the data through the repository and SQLite, while the analytics service returns aggregated results to the screen. This separates event collection, storage, and analysis.

---

## 3. Architectural Design [15 individual points]

### a. Architecture — overall system structure and components

**Diagram:**
```mermaid
sequenceDiagram
    participant UI as Compose screen
    participant VM as CampusBitesViewModel
    participant K as Kotlin repositories and TelemetriaCargas
    participant API as FastAPI backend
    participant DB as SQLite

    UI->>VM: User selects a restaurant
    VM->>K: Load details and enqueue telemetry

    par Restaurant detail
        K->>API: GET /api/v1/spots/{id}
        API->>DB: Router → service → repository
        DB-->>API: Restaurant data
        API-->>K: JSON response
        K-->>VM: DTO mapped to app model
    and Batched telemetry
        K-)API: POST /api/v1/telemetry/page-loads
        API->>DB: Store event through telemetry repository
    end

    UI->>VM: Open Popular by hour
    VM->>K: Request hourly ranking
    K->>API: GET /api/v1/analytics/spot-views-by-hour
    API->>DB: AnalyticsService → TelemetryRepository
    DB-->>API: Aggregated results
    API-->>K: JSON response
    K-->>VM: DTO mapped to app model
    VM-->>UI: Update observable state
    UI-->>UI: Compose recomposes the screen
```

**Rationale:**
The Android client separates presentation, processing, and data access. Compose screens render the interface, CampusBitesViewModel coordinates user actions and application state, and the Kotlin data layer handles API requests and telemetry. The bundled catalog provides a fallback when the catalog request is unavailable.
The backend separates HTTP endpoints from business and analytics logic, and separates that logic from SQL access and persistence. This structure keeps analytics queries and database operations out of the UI. The Android client and backend communicate over REST/HTTP with JSON. Binder and JNI are unnecessary for this client-to-server communication, and Pub/Sub would add messaging infrastructure that the current request/response flows do not require.


### b. Architecture design — component interaction and communication

Both apps (Kotlin and Flutter) talk to a single FastAPI backend through a REST API over HTTP with JSON bodies, all under `/api/v1` and in camelCase, so both clients use exactly the same contract. We use two communication styles depending on what the user is waiting for:

- **Synchronous request/response** for anything shown on screen (catalog, restaurant page, login, favorites, publishing a review). The screen waits for the answer and shows loading, error and Retry states.
- **Asynchronous, batched, fire and forget** for telemetry. Events are queued in memory and sent in the background, the user never waits for them.

#### Diagram 1. Components and communication channels

```mermaid
flowchart LR
  subgraph Phone["Android phone"]
    GPS["GPS sensor"]
    subgraph K["Kotlin app"]
      KUI["Compose screens"] --> KVM["CampusBitesViewModel"]
      KVM --> KR["SpotsRepository"]
      KR --> KAPI["Retrofit + OkHttp<br/>10 s timeout"]
      KT["TelemetriaCargas<br/>queue on Dispatchers.IO"] --> KAPI
      KR -. "no network" .-> KOFF["Local sample catalog<br/>(offline fallback)"]
    end
    subgraph F["Flutter app"]
      FUI["Screens"] --> FS["Services<br/>AuthSession, loaders"]
      FS --> FR["Repositories"]
      FR --> FAC["AuthClient<br/>adds Bearer token"]
      FT["TelemetryQueue<br/>batch every 15 s"] --> FAC
      FS --- TS[("flutter_secure_storage<br/>JWT")]
      FMAP["Taste Map<br/>flutter_map"]
    end
  end
  subgraph BE["Backend (FastAPI)"]
    RT["Routers /api/v1"] --> SV["Services"]
    SV --> RP["Repositories"]
    RP --> DB[("SQLite")]
  end
  OSM["OpenStreetMap<br/>tile server"]
  KAPI -- "HTTP REST + JSON<br/>no token yet" --> RT
  FAC -- "HTTP REST + JSON<br/>Authorization: Bearer JWT" --> RT
  FMAP -- "HTTPS GET map tiles" --> OSM
  GPS -. "geolocator" .-> FS
```

**Rationale:** A single backend serves both apps so the analytics can combine data from both of them (every telemetry event carries a `platform` field, and the BQs can be filtered by app). REST with JSON was chosen because Retrofit and Dart's `http` package consume it directly and the same endpoints work for both clients without any adapter. Inside each side the communication only goes one way through the layers (screen → logic → repository → network or database), so a screen never builds an HTTP request and a router never writes SQL. The map tiles are downloaded straight from OpenStreetMap because they are public and do not depend on our data, so sending them through our backend would only add latency. The Kotlin app does not send a token yet because login was implemented in Flutter first; its endpoints are the public ones (catalog, detail and telemetry), and adding the token there is pending.

#### Diagram 2. Authenticated communication (Flutter)

```mermaid
sequenceDiagram
  actor U as Student
  participant L as LoginScreen
  participant S as AuthSession
  participant C as AuthClient
  participant API as FastAPI
  participant DB as SQLite
  U->>L: email and password
  L->>S: logIn()
  S->>API: POST /auth/login
  API->>DB: find user and check bcrypt hash
  API-->>S: 200 accessToken (JWT, 7 days)
  S->>S: save token in secure storage
  Note over C,API: every later request
  C->>API: request + Authorization: Bearer token
  API->>API: require_user_id checks signature, expiration and version
  alt token is valid
    API-->>C: 200 with the data
  else expired or password was changed
    API-->>C: 401
    C->>S: expire(token), user goes back to login
  end
```

**Rationale:** We use a stateless JWT so the backend does not have to keep a sessions table: each request proves who the user is by itself. The token is added in one single place, `AuthClient`, which wraps the `http.Client` (Decorator), so the repositories do not know anything about authentication, and a 401 from any endpoint signs the user out in the same place. The token carries a version number (`ver`); when the user changes the password the version goes up and every old token gets a 401, which is how the other devices are signed out even though JWTs normally stay valid until they expire. The token is stored in `flutter_secure_storage` (Android Keystore) and not in plain preferences, because whoever has it can act as the user.

#### Diagram 3. Opening a restaurant page and sending telemetry in the background

```mermaid
sequenceDiagram
  actor U as Student
  participant P as Restaurant page
  participant R as SpotsRepository
  participant Q as Telemetry queue
  participant API as FastAPI
  participant DB as SQLite
  U->>P: tap a restaurant card
  P->>R: fetchSpot(id) and start stopwatch
  R->>API: GET /spots/{id}
  API->>DB: read spot, menu and reviews
  API-->>R: 200 JSON
  R-->>P: show the page
  P->>Q: enqueue restaurant_detail (durationMs, success, errorType)
  Note over P,Q: the user is not blocked, the event waits in memory
  Q->>API: POST /telemetry/page-loads with a batch
  API->>DB: INSERT OR IGNORE by eventId
  API-->>Q: 202 accepted and duplicates
  alt 5xx or no network
    Q->>Q: keep the events and retry on the next send
  end
```

**Rationale:** The page load is measured for BQ1, BQ2 and BQ10, and measuring it must not make it slower, so the event is only put in a queue and sent later in a separate request. Flutter sends the queue every 15 seconds in batches of up to 100 events, and Kotlin tries to send every time a new event arrives; both keep the events in memory if the send fails. Sending in batches means fewer requests and less battery than one request per event. Retrying is safe because every event has a unique `eventId` and the backend stores them with `INSERT OR IGNORE`, so if a batch arrives twice the duplicates are counted but not saved again (idempotent ingestion). The backend answers 202 Accepted because the client does not need anything back, only to know it can remove those events from the queue. A 4xx means the batch is invalid, so it is discarded instead of being retried forever. Known limitation: events still in memory are lost if the app is closed before the next send.

#### Diagram 4. Publishing a review (one transaction with Unit of Work)

```mermaid
sequenceDiagram
  actor U as Student
  participant W as WriteReviewScreen
  participant C as AuthClient
  participant RT as spots router
  participant SV as ReviewsService
  participant UoW as UnitOfWork
  participant DB as SQLite
  U->>W: choose stars, write comment, Publish
  W->>C: postReview()
  C->>RT: POST /spots/{id}/reviews + Bearer token
  RT->>RT: validate token and body (stars 1 to 5)
  RT->>SV: submit()
  SV->>UoW: open
  UoW->>DB: BEGIN IMMEDIATE
  SV->>DB: INSERT review (unique per spot and user)
  SV->>DB: UPDATE spot rating and total_reviews
  alt everything worked
    UoW->>DB: COMMIT
    RT-->>W: 201 with the new rating
  else already reviewed or any error
    UoW->>DB: ROLLBACK
    RT-->>W: 409 or 5xx, nothing was saved
  end
```

**Rationale:** Publishing a review is two writes: saving the review and updating the restaurant's average. If only the first one worked we would have a review that does not count in the rating, so the `UnitOfWork` puts both in one transaction: it commits only if both succeed and rolls back otherwise. The transaction starts with `BEGIN IMMEDIATE`, which takes the write lock from the beginning, so if two students rate the same place at the same time the second one waits and calculates the average over the already updated value. The duplicate check is done by a unique index in the database and not only in the app, so it cannot be skipped. For BQ10 the ratings are read from this table and not from a client event, because the server is the source of truth: a review only counts if it was really saved.

#### Communication summary

| Interaction | From → To | Style | Auth | If it fails |
|---|---|---|---|---|
| Catalog and restaurant page | Kotlin, Flutter → Backend | Synchronous REST (GET) | Not required | Error + Retry; Kotlin shows a local catalog offline |
| Signup, login, change password | Flutter → Backend | Synchronous REST (POST) | Change password needs the token | Message on the form; wrong current password is 400, not 401 |
| Favorites, nearby favorites, recommendations | Flutter → Backend | Synchronous REST | Bearer JWT | Error message; the user can try again |
| Publish review | Flutter → Backend | Synchronous REST (POST), one DB transaction | Bearer JWT | 409 if already reviewed; rollback on error |
| Telemetry | Kotlin, Flutter → Backend | Asynchronous batches (POST, 202) | Optional (Flutter sends it) | Kept in memory and retried; duplicates ignored by `eventId` |
| Analytics (BQs) | Team / dashboard → Backend | Synchronous REST (GET `/analytics/*`) | Not required | — |
| Map tiles | Flutter → OpenStreetMap | HTTPS GET | — | Tiles that fail stay blank; the pins still come from our backend |
| Location | GPS → Flutter | Device sensor (`geolocator`) | Location permission | Falls back to a default campus location |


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