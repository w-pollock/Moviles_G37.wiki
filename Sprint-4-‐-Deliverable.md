## Table of Contents

- [1. Sprint 4 Overview](#1-sprint-4-overview)
- [2. Value Proposition](#2-value-proposition)
- [3. Implemented Features](#3-implemented-features)
- [4. Implemented Views](#4-implemented-views)
- [5. Business Questions](#5-business-questions)
- [6. Micro-optimization Strategies](#6-micro-optimization-strategies)
- [7. Multi-threading Strategy](#7-multi-threading-strategy)
- [8. Local Storage Strategy](#8-local-storage-strategy)
- [9. Caching Strategy](#9-caching-strategy)
- [10. Eventual Connectivity Strategy](#10-eventual-connectivity-strategy)
- [11. Architectural Updates](#11-architectural-updates)
- [12. Ethics Video and Kanban](#12-ethics-video-and-kanban)

---

## 1. Sprint 4 Overview

For Sprint 4, we extended the SénecaMaps app with three new features, three new views, three new business questions, and two measured micro-optimizations. We also addressed the bugs reported in the Sprint 3 viva voce.

**Sprint 4 ownership by team member:**

| Team member | New feature | New view | New BQ |
|-------------|-------------|----------|--------|
| William Pollock | Route heatmap | Heatmap view | BQ12 |
| Nicolás Godoy | Real-time occupancy reports | Occupancy report view | BQ13 |
| Daniel Reales | Frequent routes with offline history | Frequent routes view | BQ3 |

**Sprint 3 bugs fixed in Sprint 4:**

- Home button in the bottom navigation bar did not return the user to the Home screen after navigating away. Fixed by correcting the navigation logic in `BottomNavBar`.
- Classes added in the Schedule Editor did not appear in the Home widget or classroom calendars. Fixed by correcting the schedule persistence and read path.

---

## 2. Value Proposition

### 2.1 Value proposition statement

SénecaMaps helps Universidad de los Andes students navigate the campus efficiently by combining indoor and outdoor navigation, real-time contextual information, and personalised shortcuts based on their own schedule and habits.

### 2.2 How implemented features support the value proposition

| Feature | Contribution to value proposition |
|---------|-----------------------------------|
| Campus map and navigation (Sprint 2) | Core navigation utility |
| Search and quick actions (Sprint 2/3) | Fast discovery of places |
| Per-user schedule and "Navigate to Class" (Sprint 3) | Personalised, context-aware navigation |
| Real-time occupancy reports (Sprint 4) | Helps students avoid crowded places and save time |
| Frequent routes (Sprint 4) | Reduces friction for repeated daily journeys |
| Route heatmap (Sprint 4) | Visualises aggregated campus movement to support navigation and planning |

### 2.3 How business questions support the value proposition

The business questions turn in-app telemetry into actionable insight: predicting peak navigation times (BQ13) lets the app warn students before they walk to a crowded place and helps optimise app performance during high-traffic periods; understanding student movement patterns (BQ3) enables future shortcut recommendations; and aggregated route heatmaps (BQ12) produce planning insights valuable to the university.

### 2.4 Proposed revenue model

| Revenue stream | Description |
|----------------|-------------|
| Institutional licensing | The university licenses the app to support new-student onboarding and campus wayfinding |
| Sponsored places | Campus cafeterias and services can be highlighted as sponsored results |
| Anonymised analytics for campus planning | Aggregated, anonymised movement and occupancy data sold to facilities management to support space-planning decisions |

### 2.5 Collected data supporting the model

The analytics pipeline already collects place views, searches, route starts, occupancy reports and session durations. This data substantiates the licensing and analytics revenue streams because it demonstrates measurable engagement and produces the aggregated insights facilities planning would pay for.

---

## 3. Implemented Features

### 3.1 Features from Sprint 2

| Feature | Description |
|---------|-------------|
| Search for buildings and rooms | Search by room or building name/code |
| Campus map exploration | Visual exploration of campus places |
| Location details | Displays selected place information |
| Navigate to class | Shortcut from schedule to route |
| Settings and account sync | Preferences and authentication |
| Analytics tracking | Event collection pipeline |
| Favorites | Frequently used places |

### 3.2 Features from Sprint 3

| Feature | Description |
|---------|-------------|
| Authentication screen | Sign in / Continue as Guest |
| Guest mode | Differentiated UI for users without an account |
| Schedule Editor | Per-user weekly schedule editor |
| Quick Action Screen | Category-filtered place lists |
| In-memory and local caching | LRU cache + local persistence for offline use |
| Session tracking | App lifecycle analytics events |
| Business Question dashboard | Aggregated BQ results |

### 3.3 New features from Sprint 4

| Feature | Description | Owner |
|---------|-------------|-------|
| Route heatmap | A heat layer over the campus map showing where students move the most, built from aggregated, anonymised route data | William Pollock |
| Real-time occupancy reports | Users report how full a place is (Empty / Medium / Full); the app shows the aggregated recent status | Nicolás Godoy |
| Frequent routes with offline history | The app records origin→destination journeys, persists them locally, and shows the user's top frequent routes | Daniel Reales |

---

## 4. Implemented Views

These three views are new in Sprint 4 and are different from the views implemented in Sprint 2 and Sprint 3.

| View | Description | Owner |
|------|-------------|-------|
| Heatmap view | Displays the campus map with a heat layer of aggregated route data and a time filter | William Pollock |
| Occupancy report view | Lets the user submit an occupancy level and shows the recent aggregated status for the place | Nicolás Godoy |
| Frequent routes view | Lists the user's most repeated routes with quick re-navigation buttons | Daniel Reales |

---

## 5. Business Questions

All Sprint 4 business questions are taken from our original Sprint 1 business question definition deliverable. The table below differentiates which BQs belong to each sprint.

### 5.1 BQs from Sprint 2

| ID | Type | Business Question |
|----|------|-------------------|
| BQ4 | 2 | What are the places students visit/avoid the most? |
| BQ6 | 2 | What are the main features used in the long term? |
| BQ10 | 3 | For underused features, what are the common user paths before abandoning them? |

### 5.2 BQs from Sprint 3

| ID | Type | Business Question |
|----|------|-------------------|
| BQ2 | 1 | What is the average app launch time and screen loading time across devices? |
| BQ9 | 3 | Which features of the app are rarely or never used by students? |
| BQ11 | 4 | What predictive insights can we derive from students' route data to recommend personalized shortcuts or alternative paths? |

### 5.3 New BQs from Sprint 4

| ID | Type | Business Question | Owner |
|----|------|-------------------|-------|
| BQ3 | 2 | What are the students' moving patterns around the campus? | Daniel Reales |
| BQ12 | 4 | How can aggregated, anonymized route heatmaps help the university improve campus planning? | William Pollock |
| BQ13 | 5 (1, 3 & 4) | How can we leverage user behavior analytics and telemetry data to predict peak campus navigation times and proactively optimize app performance while improving route recommendations? | Nicolás Godoy |

### 5.4 BQ type distribution check

The following table confirms that the number of questions used per type does not exceed the number of questions of that type defined in the Sprint 1 deliverable.

| Type | Available in Sprint 1 list | Used across Sprint 2 + 3 + 4 | Within limit? |
|------|----------------------------|------------------------------|---------------|
| Type 1 | 2 | 1 (BQ2) | Yes |
| Type 2 | 4 | 3 (BQ4, BQ6, BQ3) | Yes |
| Type 3 | 4 | 2 (BQ10, BQ9) | Yes |
| Type 4 | 2 | 2 (BQ11, BQ12) | Yes |
| Type 5 | 2 | 1 (BQ13) | Yes |

### 5.5 New events added for Sprint 4

| Event name | Description | Main parameters | Supports BQ |
|------------|-------------|-----------------|-------------|
| `occupancy_reported` | A user submits an occupancy level | `place_id`, `level`, `timestamp` | BQ13 |
| `route_recorded` | An origin→destination journey is recorded | `origin_id`, `destination_id`, `timestamp` | BQ3, BQ12 |
| `heatmap_viewed` | A user opens the route heatmap view | `timestamp`, `time_filter` | BQ12 |

---

## 6. Micro-optimization Strategies

This section documents two micro-optimizations. For each one we show the profiling results before the change, the implementation, and the profiling results after the change, as required by the sprint instructions.

### 6.1 Micro-optimization 1 - Heatmap rendering memory footprint

**6.1.1 Profiling before optimization**

[INSERT screenshot of Android Studio Memory Profiler showing the memory peak while rendering the heatmap before the optimization. Note the peak value in MB.]

Description of the problem observed: when the heatmap view builds the heat layer from the full, unfiltered set of route points, the Memory Profiler shows a large allocation spike and the garbage collector runs frequently, causing visible jank while the map renders.

**6.1.2 Implementation**

[INSERT code snippet of the optimized heatmap building - for example, downsampling or bucketing route points before passing them to the HeatmapTileProvider, and reusing the provider instance instead of recreating it.]

The optimization aggregates nearby route points into buckets before building the heat layer, so the provider processes far fewer data points without changing the visual result.

**6.1.3 Profiling after optimization**

[INSERT screenshot of the Memory Profiler after the optimization, showing the reduced memory peak. Note the new peak value in MB.]

**6.1.4 Justification**

Bucketing route points reduces the number of objects allocated when building the heat layer, which lowers peak memory consumption and the frequency of garbage-collection pauses, producing a measurably smoother map render.

### 6.2 Micro-optimization 2 - Unnecessary recompositions in a list

**6.2.1 Profiling before optimization**

[INSERT screenshot of the Layout Inspector / recomposition counts showing how many times list items recompose before the optimization.]

Description of the problem observed: the list recomposes more items than necessary on every state change because the items lack stable keys and the data class is treated as unstable.

**6.2.2 Implementation**

[INSERT code snippet showing the added `key` parameter in the `items()` call, the data class marked stable, and any `remember` added.]

**6.2.3 Profiling after optimization**

[INSERT screenshot of the recomposition counts after the optimization, showing fewer recompositions.]

**6.2.4 Justification**

Providing stable keys lets Compose skip recomposing list items whose data has not changed, reducing CPU work on every state update and improving scroll performance.

---

## 7. Multi-threading Strategy

### 7.1 Strategy overview

We use Kotlin Coroutines with explicit dispatcher selection. All asynchronous work is scoped to `viewModelScope` so it is cancelled automatically when the ViewModel is cleared.

### 7.2 Dispatchers used

| Dispatcher | Use case |
|-----------|----------|
| `Dispatchers.IO` | Firestore reads/writes, local storage, occupancy aggregation, frequent-route counting, heatmap point aggregation |
| `Dispatchers.Main` | UI state updates and Compose recomposition |

### 7.3 Sprint 4 implementations

The frequent-routes feature aggregates the recorded journeys on `Dispatchers.IO` to compute the user's top routes without blocking the UI. The heatmap feature aggregates and buckets route points on `Dispatchers.IO` before rendering. The occupancy feature submits and aggregates reports off the main thread as well.

---

## 8. Local Storage Strategy

### 8.1 Strategy overview

[Describe the local storage approach used by the frequent-routes feature - for example SharedPreferences with JSON, or Room. Keep this consistent with what the code actually does.]

### 8.2 What is persisted

| Data | Storage | Purpose |
|------|---------|---------|
| Frequent route history | [local storage mechanism] | Offline access to the user's repeated routes |
| Places catalogue | SharedPreferences JSON cache (from Sprint 3) | Offline map and search |

---

## 9. Caching Strategy

### 9.1 Strategy overview

The route heatmap caches the aggregated heat data in memory so that reopening the heatmap view, or switching the time filter back to a previously computed value, does not require recomputing the aggregation or re-reading the route data.

### 9.2 How it is used

When the heatmap view requests aggregated data for a given time filter, the app checks the in-memory cache first and only recomputes the aggregation on a miss. Each computed result is stored in the cache keyed by its time filter.

---

## 10. Eventual Connectivity Strategy

### 10.1 Scenarios we handle

| Scenario | App behavior |
|----------|--------------|
| Submit occupancy report offline | The report is queued locally and sent when connectivity returns |
| Open heatmap offline | The last cached aggregated heat data is displayed |
| Open frequent routes offline | Route history loads from local storage |
| Cold start offline | Cached places, schedule and routes remain available |

### 10.2 Implementation components

- `ConnectivityObserver` - exposes the current network state as a Flow.
- Local persistence layers - places cache, route history, queued occupancy reports.
- Offline banners - each protected view shows a contextual offline message.

---

## 11. Architectural Updates

### 11.1 New components added in Sprint 4

| Component | Purpose |
|-----------|---------|
| Heatmap view + ViewModel | Route heatmap rendering and aggregation |
| Occupancy report view + ViewModel | Occupancy reporting and aggregation |
| Frequent routes view + ViewModel | Frequent route history and display |
| Occupancy and route repositories | Data access for the new features |

### 11.2 Bug fixes

The Sprint 3 navigation bug (Home button) and the schedule visibility bug were fixed and verified on a real device.

---

## 12. Ethics Video and Kanban

### 12.1 Ethics Video Link

Link: [to be added]

### 12.2 Kanban Board

Kanban for Sprint 4: https://github.com/users/w-pollock/projects/6