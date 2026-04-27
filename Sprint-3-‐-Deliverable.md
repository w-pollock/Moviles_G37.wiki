## Table of Contents

- [1. Sprint 3 Overview](#1-sprint-3-overview)
- [2. Implemented Features](#2-implemented-features)
- [3. Business Questions (BQs)](#3-business-questions-bqs)
- [4. Multi-threading Strategy](#4-multi-threading-strategy)
- [5. Local Storage Strategy](#5-local-storage-strategy)
- [6. Caching Strategy](#6-caching-strategy)
- [7. Eventual Connectivity Strategy](#7-eventual-connectivity-strategy)
- [8. Architectural Updates](#8-architectural-updates)
- [9. Ethics Video and Kanban](#9-ethics-video-and-kanban)

---

## 1. Sprint 3 Overview

For Sprint 3, our Kotlin subgroup (3 members) extended the Sprint 2 foundation by introducing three new Business Questions, an in-memory cache, a local persistence layer for offline support, a session-tracking pipeline, and a dedicated analytics repository for BQ aggregations.

**BQ ownership for Sprint 3:**

| Team member | Assigned BQ |
|-------------|-------------|
| William Pollock | BQ2 (top searched places) |
| Nicolás Godoy | BQ9 (map vs search usage frequency) |
| Daniel Reales | BQ11 (average session duration) |

A fourth BQ (BQ10 — most favorited places) is also surfaced in the Analytics Dashboard. It is a refinement of the Sprint 2 implementation and is presented alongside the new BQs for completeness, but it does not count as one of the three new questions required by Sprint 3.

---

## 2. Implemented Features

### 2.1 Features carried over from Sprint 2

| Feature | Description | Status |
|--------|-------------|--------|
| Search for buildings and rooms | Search by room or building name/code | Maintained |
| Campus map exploration | Visual exploration of campus places | Maintained |
| Location details | Displays selected place information | Maintained |
| Navigate to class | Shortcut from schedule to route | Maintained |
| Settings and Uniandes account sync | Preferences and authentication | Maintained |
| Analytics tracking | Event collection pipeline | Maintained |
| Favorites | Frequently used places | Maintained |

### 2.2 New features added in Sprint 3

| Feature | Description | Supports |
|--------|-------------|----------|
| Authentication screen | Initial Sign In / Continue as Guest screen | Auth requirement |
| Guest mode | Differentiated UI for users without an account (banners on Home, Favorites, LocationDetails) | UX |
| Schedule Editor | Per-user weekly schedule editor under Settings | BQ11, classroom calendars |
| Quick Action Screen | Filtered list of campus places by category (food, study, restrooms) | Smart feature |
| Per-user data isolation | Schedule, favorites, recent searches and preferences stored under `users/{uid}` | Multi-user support |
| In-memory LRU cache | Cached places list and individual place lookups with TTL | Caching, performance |
| Local storage of places | SharedPreferences-backed JSON cache so the map and search work offline | Eventual connectivity |
| 3-tier read strategy | Memory → local storage → Firestore fallback | Multi-threading + Caching + Connectivity |
| Session tracking | App lifecycle hooks emit `session_started`, `session_ended` and `app_opened` | BQ11 |
| Business Question dashboard | New `BQAnalyticsRepository` aggregates the four BQs from the analytics_events collection | All Sprint 3 BQs |

### 2.3 Required Sprint 2 functionalities — current state

| Required category | Functionality | Where it appears |
|-------------------|---------------|------------------|
| Sensor | User location / GPS in map navigation | Map view |
| Type 2 question | Place visit analysis through tracked location interactions | Map + Location details |
| Context aware | "Navigate to Class" based on current schedule and context | Home view |
| Smart feature | Recommended quick actions and navigation shortcuts | Home / Search / QuickAction |
| Authentication | Email + password sign in, anonymous guest mode | AuthScreen / Settings |
| External service | Firestore + Google Maps SDK | Map / data layer |

---

## 3. Business Questions (BQs)

### 3.1 New BQs implemented in Sprint 3

These are the three new business questions implemented for Sprint 3, one per team member as required:

| ID | Type | Business Question | Owner |
|----|------|-------------------|-------|
| BQ2 | 2 | What are the most searched places by students? | William Pollock |
| BQ9 | 2 | How frequently do users use the map versus the search feature? | Nicolás Godoy |
| BQ11 | 2 | What is the average user session duration? | Daniel Reales |

### 3.2 BQ carried over and refined from Sprint 2

| ID | Type | Business Question | Notes |
|----|------|-------------------|-------|
| BQ10 | 2 | Which are the most favorited places on campus? | Originally implemented in Sprint 2 with a different framing. The Sprint 3 version reuses the new `favorite_added` event pipeline and is surfaced through the same `BQAnalyticsRepository` as the new BQs, so the dashboard shows all four results side by side. |

### 3.3 Rationale for selected BQs

- **BQ2** identifies which buildings and rooms generate the most search traffic. This helps prioritise which places to surface as suggestions and which to enrich with additional metadata. It is grounded in the existing `place_viewed` event with `source_screen = "search"`.
- **BQ9** compares two competing entry points — the visual map versus the textual search — to understand which discovery pattern dominates. It uses `screen_view` for map views and `search_submitted` for searches.
- **BQ11** measures average engagement per session. The `BQAnalyticsRepository` listens to `Activity.onStop` and `onRestart` to emit `session_started` and `session_ended` with a duration payload.
- **BQ10** complements the favorites feature by ranking which places students choose to save. It was refined from the Sprint 2 version to consume the same analytics events as the new BQs and is presented in the dashboard alongside them for completeness, even though it does not count toward the three new BQs required by Sprint 3.

### 3.4 New events added for Sprint 3

| Event name | Description | Main parameters | Supports BQ |
|------------|-------------|-----------------|-------------|
| `app_opened` | Emitted on `MainActivity.onCreate` | `timestamp` | All |
| `session_started` | Emitted when the app comes to foreground | `timestamp` | BQ11 |
| `session_ended` | Emitted when the app is backgrounded | `session_duration_ms`, `user_id` | BQ11 |

---

## 4. Multi-threading Strategy

### 4.1 Strategy overview

We use **Kotlin Coroutines** with explicit dispatcher selection to keep blocking operations off the main thread. All asynchronous work is scoped to `viewModelScope` or `lifecycleScope` to ensure proper lifecycle management.

### 4.2 Dispatchers used

| Dispatcher | Use case |
|-----------|----------|
| `Dispatchers.IO` | Firestore reads and writes, JSON serialisation/deserialisation in `LocalPlacesDao`, places fetch and seed |
| `Dispatchers.Main` | UI state updates and Compose recomposition |

### 4.3 Concrete implementations

**Combined I/O + Main in `PlacesRepository`:**

Every read goes through `withContext(Dispatchers.IO)` so the JSON parsing, SharedPreferences reads and Firestore network calls never block the UI thread. The result is collected back on the Main dispatcher inside the calling ViewModel:

```kotlin
suspend fun getPlaces(): List<PlaceInfo> = withContext(Dispatchers.IO) {
    CacheManager.getPlaces()?.let { return@withContext it }
    localDao?.loadPlaces()?.let {
        CacheManager.putPlaces(it)
        return@withContext it
    }
    fetchFromFirestore()
}
```

**Background seed at startup:**

`MainActivity.onCreate` launches a coroutine in `lifecycleScope`, then dispatches the Firestore seed onto IO so the splash never waits on the network:

```kotlin
lifecycleScope.launch {
    launch(Dispatchers.IO) {
        PlacesRepository(applicationContext).seedIfEmpty()
    }
    AppPreferences.load()
}
```

**Reactive auth + preferences:**

`SettingsViewModel` collects `AppPreferences.preferences` as a Flow inside `viewModelScope`, automatically marshalling state changes back to the Main thread for Compose.

### 4.4 Rationale

Coroutines integrate naturally with Compose's state-driven UI. Using `Dispatchers.IO` for blocking operations and the implicit Main switch on Compose state writes prevents ANRs and keeps the app responsive even on slow networks. The simple "IO for work, Main for state" split is sufficient for the scope of Sprint 3 and is easy to reason about during the viva.

---

## 5. Local Storage Strategy

### 5.1 Strategy overview

We use **SharedPreferences with JSON serialisation** to persist the places catalogue locally. This decision keeps the offline experience working without introducing a relational database dependency, which would have required additional Gradle plugins (KSP, Room compiler) and migration scripts that were out of scope for this sprint.

### 5.2 What is persisted

| Data | Storage | Purpose |
|------|---------|---------|
| Places catalogue (~20 entries) | SharedPreferences (`seneca_places_cache.xml`) as a serialised JSON array | Offline map and search |
| User preferences (3D, indoor, accessible routes, walking speed) | Firestore (`users/{uid}/preferences/current`) mirrored in `AppPreferences` StateFlow | Persisted personalisation |
| Per-user schedule, favorites, recent searches | Firestore (`users/{uid}/...` subcollections) | Per-user state |

### 5.3 Implementation details — `LocalPlacesDao`

`LocalPlacesDao` exposes three operations: `savePlaces`, `loadPlaces` and `clear`. Each entry is encoded as a `JSONObject` with the same schema as the Firestore document so the round-trip is lossless:

```kotlin
val obj = JSONObject().apply {
    put("id", p.id)
    put("name", p.name)
    put("category", p.category)
    put("latitude", p.latitude)
    put("longitude", p.longitude)
    ...
}
```

A 24-hour TTL is enforced on read. If the cached snapshot is older than 24 hours, `loadPlaces()` returns `null` and the repository falls through to Firestore.

### 5.4 Rationale

SharedPreferences is well-suited to a small, append-only catalogue like the campus places list. The JSON encoding is straightforward, the file is automatically backed up by Android's auto-backup, and there are no Gradle plugin dependencies to manage. For larger or relationally-structured data we would migrate to Room in a future sprint.

---

## 6. Caching Strategy

### 6.1 Strategy overview

We implement an **in-memory LRU cache** (`CacheManager`) that sits on top of the local storage and Firestore tiers. The cache is a process-wide singleton holding two structures:

| Cache | Type | Capacity | Purpose |
|-------|------|----------|---------|
| `placesCache` | `LruCache<String, List<PlaceInfo>>` | 1 entry, key = "all" | Whole-catalogue snapshot for the map and search |
| `placeByIdCache` | `LruCache<String, PlaceInfo>` | 200 entries | Individual place lookups for LocationDetails |

A 5-minute TTL gates the catalogue read so the cache is refreshed against Firestore at most every 5 minutes per session.

### 6.2 How callers use it

`PlacesRepository.getPlaces()` consults the cache first and only falls through to local storage and Firestore on miss or expiry. Every successful Firestore fetch repopulates the cache via `CacheManager.putPlaces(result)` so subsequent reads are O(1).

`getPlaceById(id)` first checks `placeByIdCache`, then the in-memory full list, then a Firestore document lookup as a last resort.

### 6.3 Rationale

The LRU eviction policy bounds memory consumption automatically. Since users typically revisit a small set of places repeatedly (their classrooms, their cafeteria, their main entrance), even a small `placeByIdCache` captures most of the benefit. The 5-minute TTL is a pragmatic balance between freshness and traffic — the campus catalogue rarely changes hour-to-hour, so refreshing more often would only waste bandwidth.

---

## 7. Eventual Connectivity Strategy

### 7.1 Scenarios we handle

We identified and actively manage the following eventual connectivity scenarios:

| Scenario | User behavior | App behavior |
|----------|---------------|--------------|
| Cold start offline | User opens the app without connection | App reads cached places from `LocalPlacesDao`; map and search are functional |
| Goes offline during session | Connection drops mid-use | Subsequent place reads hit the in-memory cache or local storage transparently; no error is shown |
| Offline search | User types a query without connection | Search runs against the cached places list in memory |
| Stale cache on reconnect | Cache is older than 24 hours | TTL check forces a network refresh on the next read; cache is refilled |

### 7.2 Implementation components

- **`LocalPlacesDao`** — Persists the places catalogue as JSON in SharedPreferences with a 24-hour TTL. This is the durable layer that survives process death.
- **`CacheManager`** — In-memory LRU layer with a 5-minute TTL. Acts as the first read tier so repeated lookups in the same session never touch storage.
- **`ConnectivityObserver`** — Flow-based wrapper around Android's `ConnectivityManager` exposing the current online/offline status as a `Flow<Boolean>`. Available for future UI integrations such as offline banners and retry-on-reconnect workers.
- **3-tier `PlacesRepository`** — Memory cache → local storage → Firestore. Each miss falls through to the next tier, and every Firestore success backfills both upstream layers.

### 7.3 Rationale

Our user base consists of students on a university campus where Wi-Fi coverage is inconsistent across buildings. A student walking between buildings may briefly lose connection, so offline resilience is critical. Persisting the places catalogue locally means the map and search work even on a cold start with no connection. The 24-hour TTL guarantees the data is refreshed at least once per day under normal use without burning bandwidth on every launch.

---

## 8. Architectural Updates

### 8.1 New components added in Sprint 3

| Component | Purpose |
|-----------|---------|
| `CacheManager` | Process-wide in-memory LRU cache for places |
| `LocalPlacesDao` | SharedPreferences-backed JSON persistence for places |
| `ConnectivityObserver` | Flow API for current network state |
| `BQAnalyticsRepository` | Aggregates analytics events into BQ-shaped queries |
| `AuthScreen` + `AuthViewModel` | Initial sign-in / guest entry flow |
| `AppAuth` | Reactive auth state singleton |
| `AppPreferences` | Reactive user preferences singleton |
| `ScheduleEditorScreen` + `ScheduleEditorViewModel` | Per-user schedule CRUD |
| `QuickActionScreen` + `QuickActionViewModel` | Category-filtered place lists |

### 8.2 MVVM completion

Sprint 2 identified MVVM as a gap. In Sprint 3 every screen now has a dedicated `ViewModel` exposing UI state via `StateFlow`. This enables proper scoping of coroutines (`viewModelScope`), testability and configuration-change resilience.

### 8.3 Updated architectural decisions

| Decision | Rationale |
|----------|-----------|
| `PlacesRepository` is the single coordinator of cache + local storage + Firestore | Hides complexity from ViewModels and gives a single source of truth |
| ViewModels expose `StateFlow` | Integrates naturally with Compose and supports auth-aware UI |
| `CacheManager` and `AppAuth` are singletons | Allows cross-screen sharing without extra wiring |
| `BQAnalyticsRepository` queries Firestore directly | Lets the dashboard run completely server-side without any local aggregation |

---

## 9. Ethics Video and Kanban

### 9.1 Ethics Video Link

Link: [Ethics Video](https://youtu.be/810y68ivv2M)

### 9.2 Kanban Board

Kanban for Sprint 3: [Kanban](https://github.com/users/w-pollock/projects/4)