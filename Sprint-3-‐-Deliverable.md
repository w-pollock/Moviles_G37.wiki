# Sprint 3 - Deliverable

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

For Sprint 3, our Kotlin subgroup (3 members) continued building on the Sprint 2 foundation by adding three new Business Questions and implementing four required technical strategies: multi-threading, local storage, caching, and eventual connectivity.

**BQ ownership for Sprint 3:**

| Team member | Assigned BQ | Responsibility |
|-------------|-------------|----------------|
| William Pollock | BQ2 | App performance metrics (launch and loading time) |
| Nicolás Godoy | BQ11 | Predictive shortcut recommendations from route history |
| Daniel Reales | BQ9 | Identification of rarely or never used features |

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
| Offline mode | App stays functional without connectivity across 5 protected views | Eventual connectivity |
| Route history | Persistent log of completed routes | BQ11 |
| Feature usage tracking | Per-feature counters persisted locally | BQ9 |
| Performance monitoring | Launch time and screen load timing | BQ2 |
| Predictive shortcut suggestions | Personalized recommendations based on route history | BQ11 |
| Offline analytics queue | Events stored locally when offline, flushed on reconnect | Eventual connectivity |
| In-memory cache layer | LRU cache for places, routes and search results | Caching + BQ2 |

---

## 3. Business Questions (BQs)

### 3.1 Selected BQs for Sprint 3

| ID | Type | Business Question | Different from Sprint 2? |
|----|------|-------------------|--------------------------|
| BQ2 | 1 | What is the average app launch time and screen loading time across devices? | Yes |
| BQ9 | 3 | Which features of the app are rarely or never used by students? | Yes |
| BQ11 | 4 | What predictive insights can we derive from students' route data to recommend personalized shortcuts or alternative paths? | Yes |

These questions are all distinct from Sprint 2 (BQ4, BQ6, BQ10) and come from our Sprint 1 definition deliverable.

### 3.2 Rationale for selected BQs

- **BQ2 (Type 1)** focuses on performance telemetry. It is a measurable, quantitative question that directly connects with our caching and local storage strategies, allowing us to demonstrate performance improvements with concrete data.
- **BQ9 (Type 3)** extends the feature-usage analysis started in BQ6 by identifying features that are underutilized. It leverages the same event model (`screen_view`, `quick_action_clicked`) but adds persistent local counters.
- **BQ11 (Type 4)** provides predictive value to users. By analyzing route history stored locally, the app can recommend shortcuts and alternative paths; this is a higher-complexity question that justifies multi-threading for background analysis.

### 3.3 Type distribution check

Across Sprint 2 and Sprint 3 combined, our BQ distribution is:

| Type | Sprint 2 | Sprint 3 | Total |
|------|----------|----------|-------|
| Type 1 | 0 | 1 (BQ2) | 1 |
| Type 2 | 2 (BQ4, BQ6) | 0 | 2 |
| Type 3 | 1 (BQ10) | 1 (BQ9) | 2 |
| Type 4 | 0 | 1 (BQ11) | 1 |

### 3.4 New events added for Sprint 3

| Event name | Description | Main parameters | Supports BQ |
|------------|-------------|-----------------|-------------|
| `app_launch_time` | Measures cold start duration | `duration_ms`, `device_model`, `android_version` | BQ2 |
| `screen_load_time` | Measures time from navigation to first frame | `screen_name`, `duration_ms` | BQ2 |
| `feature_interaction` | Generic counter of feature usage | `feature_id`, `timestamp` | BQ9 |
| `shortcut_recommended` | Shortcut shown to the user | `origin`, `destination`, `confidence` | BQ11 |
| `shortcut_accepted` | User accepted a recommended shortcut | `origin`, `destination` | BQ11 |

---

## 4. Multi-threading Strategy

### 4.1 Strategy overview

We use **Kotlin Coroutines** as the primary concurrency primitive, combining multiple dispatchers and nested coroutines to cover different concurrency scenarios. All asynchronous work is scoped to `viewModelScope` to ensure proper lifecycle management.

### 4.2 Dispatchers used

| Dispatcher | Use case |
|-----------|----------|
| `Dispatchers.IO` | Network calls (Google Maps API, Firebase), Room database operations, analytics event upload |
| `Dispatchers.Main` | UI state updates, Compose state changes |
| `Dispatchers.Default` | Route history analysis (BQ11 pattern detection) |

### 4.3 Concrete implementations

**Nested coroutines with I/O (MapViewModel):**

When a user starts a route, a parent coroutine is launched on `Dispatchers.IO`. Inside it, two child coroutines run in parallel: one calls the Google Maps Directions API, the other persists the `route_started` event to Room. Only after both complete does execution switch to `Dispatchers.Main` to update the UI state.

```kotlin
viewModelScope.launch(Dispatchers.IO) {
    val routeDeferred = async { directionsApi.getRoute(origin, destination) }
    val eventDeferred = async { eventDao.insert(routeStartedEvent) }
    val route = routeDeferred.await()
    eventDeferred.await()
    withContext(Dispatchers.Main) {
        _uiState.update { it.copy(activeRoute = route) }
    }
}
```

**I/O + Main combination (HomeViewModel):**

On Home screen load, the ViewModel fetches today's schedule and suggested places in parallel on `Dispatchers.IO`, then posts the combined result on `Dispatchers.Main`.

**Background analysis (BQ11):**

Route pattern analysis for shortcut recommendations runs on `Dispatchers.Default` to avoid blocking other I/O operations, reading from Room and computing frequency-based suggestions.

### 4.4 Rationale

Coroutines fit naturally with Compose's state-driven UI. Using `Dispatchers.IO` for blocking operations and `Dispatchers.Main` for UI updates prevents ANRs and keeps the app responsive. Nested coroutines with `async/await` allow parallel execution where operations are independent, reducing total wait time on critical paths such as route start.

---

## 5. Local Storage Strategy

### 5.1 Strategy overview

We use a **two-layer local storage approach**: Room for structured relational data and DataStore for preferences and lightweight state.

### 5.2 Room database - schema

| Table | Purpose | Supports |
|-------|---------|----------|
| `places` | Cached campus places with coordinates and metadata | BQ4 (from Sprint 2), offline mode |
| `route_history` | Every completed route with origin, destination, duration, timestamp | BQ11 |
| `feature_usage` | Counter per feature with last-used timestamp | BQ9 |
| `favorites` | User favorite places | Offline mode |
| `pending_events` | Analytics events queued while offline | Eventual connectivity |
| `search_cache` | Recent search queries and results | Offline search |

### 5.3 DataStore - preferences

DataStore Preferences is used for lightweight, non-relational state:

- User language and theme preferences
- Map display preferences (satellite / standard)
- Accessibility options
- Last successful sync timestamp
- Cached `userId` and authentication token

### 5.4 Rationale

- **Room** provides a type-safe relational API with compile-time query verification. It is the right fit for the structured data that drives our BQs - route history analysis (BQ11) and feature usage counters (BQ9) both require relational queries with aggregations.
- **DataStore** replaces SharedPreferences with a coroutine-friendly, type-safe API. It is ideal for user preferences and small state values that do not require relational queries.
- Using both gives us broader coverage of local storage strategies and matches each tool to its appropriate use case.

---

## 6. Caching Strategy

### 6.1 Strategy overview

We implement a **two-tier caching strategy**: an image caching library for remote assets and a manual in-memory LRU cache for frequently accessed domain objects.

### 6.2 Image caching - Coil

Coil is used for all remote image loading (place photos, category icons). It provides automatic memory and disk caching, lifecycle-aware loading, and integrates seamlessly with Compose via `AsyncImage`.

### 6.3 In-memory LRU cache

A manual `LruCache` layer sits between the ViewModels and the data sources (Room / Retrofit). Three dedicated caches are used:

| Cache | Max size | Key | Value | Purpose |
|-------|----------|-----|-------|---------|
| `placesCache` | 20 entries | `placeId: String` | `Place` | Avoid re-querying Room for recently viewed places |
| `routesCache` | 10 entries | `"$origin->$destination"` | `Route` | Avoid repeated Google Maps API calls for the same route |
| `searchCache` | 15 entries | `query: String` | `List<Place>` | Show instant results for repeated searches |

### 6.4 Rationale

- Using **Coil** handles the image caching scenario with a well-tested library rather than reinventing the wheel.
- The **LruCache** layer directly improves the metrics measured by **BQ2** - by serving hot data from memory we reduce screen load time significantly. The LRU eviction policy ensures we never exceed a bounded memory footprint, which is important on low-end devices.
- The size of each cache was chosen based on expected user behavior: users typically revisit a small set of places and routes repeatedly, so small caches capture most of the benefit at minimal memory cost.

---

## 7. Eventual Connectivity Strategy

### 7.1 Scenarios we handle

We identified and actively manage the following eventual connectivity scenarios:

| Scenario | User behavior | App behavior |
|----------|---------------|--------------|
| Cold start offline | User opens the app without connection | App loads cached schedule, cached favorites and cached places; offline indicator shown in top bar |
| Goes offline during session | Connection drops mid-use | Network-dependent actions show contextual messages; all other navigation continues working |
| Offline search | User types a query without connection | Search runs against `places` and `search_cache` tables in Room |
| Offline favorites | User marks / unmarks favorites | Change is applied immediately locally and queued for sync |
| Returns online | Connection is restored | `WorkManager` job flushes `pending_events` and syncs favorite changes |

### 7.2 Protected views

All main views remain functional without connectivity (no global "no connection" screen):

| View | Offline behavior |
|------|------------------|
| Home | Displays cached schedule and last known quick actions |
| Map | Shows cached markers from Room; notifies that new route calculation requires connection |
| Search | Searches against local Room cache; shows only cached results |
| Favorites | Fully functional - reads from and writes to Room |
| Location Details | Displays cached place data |

### 7.3 Implementation components

- **`ConnectivityObserver`** - Flow-based wrapper around `ConnectivityManager` that exposes the current network state to every ViewModel
- **`pending_events` queue in Room** - Any analytics event emitted while offline is written here first
- **`SyncWorker` (WorkManager)** - Runs when connectivity returns, flushes the queue, and syncs favorite changes to the backend
- **NetworkBoundResource pattern** - Repository layer always returns data from Room first (cache-first), then attempts a network refresh in the background

### 7.4 Rationale

- Our user base consists of students on a university campus where Wi-Fi coverage is inconsistent across buildings. A student starting a route between buildings may lose connection mid-session, so offline resilience is critical to the product.
- Queueing events instead of dropping them protects the integrity of our analytics pipeline, which is essential for answering BQ9 and BQ11 accurately.
- The cache-first approach (NetworkBoundResource) gives instant UI responses and contributes directly to BQ2 metrics.

---

## 8. Architectural Updates

### 8.1 Layers added in Sprint 3

The Sprint 2 layered architecture was extended with a dedicated **Data layer** consisting of:

- **Room database** with DAOs per entity
- **DataStore** preferences instance
- **LRU cache layer** wrapping DAOs
- **Connectivity observer**
- **Sync worker** (WorkManager)
- **Repository classes** (`PlaceRepository`, `RouteRepository`, `AnalyticsRepository`, `FavoritesRepository`) that coordinate cache, local database, and remote data sources using the NetworkBoundResource pattern

### 8.2 MVVM completion

Sprint 2 identified MVVM as a gap. In Sprint 3 we completed the MVVM migration (each screen now has a dedicated `ViewModel` exposing UI state via `StateFlow`). This enables proper scoping of coroutines (`viewModelScope`), testability, and configuration-change resilience.

### 8.3 Updated architectural decisions

| Decision | Rationale |
|----------|-----------|
| Repositories coordinate cache + Room + remote | Gives ViewModels a single source of truth and hides the complexity of the three-tier data access |
| ViewModels expose `StateFlow` | Integrates naturally with Compose and supports offline state propagation |
| WorkManager for sync | Guarantees that pending events will eventually be flushed even if the app is killed |
| ConnectivityObserver as a Flow | Allows any ViewModel to reactively respond to network changes |

---

## 9. Ethics Video and Kanban

### 9.1 Ethics Video Link

Link: FALTA LINK

### 9.2 Kanban Board

Kanban for Sprint 3: FALTA HACER KANBAN