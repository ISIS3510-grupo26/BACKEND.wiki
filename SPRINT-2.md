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
| 1 |1 y 2 |Tomas Diaz |1 | BQ1 muestra si la asincronía y los endpoints livianos funcionan, y BQ2 si los timeouts, reintentos y respaldo offline son suficientes.|
| 2 |11 |Lucas Galindo |4 | This BQ helps understand which are rush hours so we can offer ad spots to restaurants|
| 3 | 5/7 |Camilo Linares | 2/3 | BQ5 validates that the favorites filter, GPS, and opening hours work end-to-end, and BQ7 validates that authentication plus telemetry correctly capture distinct users adopting the favorites feature month over month. |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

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
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

---

## 4. List of Implemented Features [0 individual points]

| # | Feature | Responsible member(s) | App ( Android / Backend) |
|---|---|---|---|
| 1 | Hourly analytics endpoint for BQ11, aggregates page views and searches per restaurant by local hour | Lucas Galindo | Backend |
| 2 | "Popular by hour" screen, full 24-hour ranking with views vs searches breakdown and navigation to each restaurant | Lucas Galindo | Kotlin |
| 3 |Email/password authentication (signup, login, JWT, session restore) | Camilo Linares|Backend + Flutter|
| 4 |Favorites sync (heart toggle saves/removes on the server, reconciles on load) | Camilo Linares | Backend + Flutter|
| 5 |Nearby open favorites search for BQ5 (GPS + opening hours + walking distance)backed by a telemetry queue feeding monthly active favoriters analytics (BQ7)| Camilo Linares| Backend + Flutter |
| 6 | | | |