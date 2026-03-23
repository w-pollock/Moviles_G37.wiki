## Table of Contents

- [1. Business Questions (BQs)](#1-business-questions-bqs)
- [2. Analytics Pipeline](#2-analytics-pipeline)
- [3. Architectural Design](#3-architectural-design)
- [4. Implemented Features](#4-implemented-features)
- [5. Implemented Views](#5-implemented-views)
- [6. Ethics Video and Kanban](#6-ethics-video-and-kanban)

---

## 1. Business Questions (BQs)

Our Kotlin subgroup consists of **3 members**, so each member implemented **one BQ** and at least **one coded view**, as required for Sprint 2.

### 1.1 Selected BQs

The following business questions were selected for Sprint 2:

| ID | Type | Business Question | Implemented in Sprint 2? |
|----|------|-------------------|--------------------------|
| BQ4 | 2 | What are the places students visit/avoid the most? | Yes |
| BQ6 | 2 | What are the main features used in the long term? | Yes |
| BQ10 | 3 | For underused features, what are the common user paths before abandoning them? | Yes |



### 1.2 Rationale for selected BQs

We selected these business questions because they are more feasible, measurable, and aligned with the type of data that our application can realistically collect during Sprint 2.

- **BQ4** focuses on the places students visit or avoid most. This is a realistic question because it can be answered using interaction data such as place views, selected destinations, route starts, and repeated visits to specific locations.
- **BQ6** focuses on long-term feature usage. This question is useful because it helps us understand which parts of the application provide sustained value over time, rather than only measuring isolated interactions.
- **BQ10** focuses on abandonment patterns in underused features. This is especially valuable because it allows us to identify friction points in the user experience and understand where users stop interacting before completing a flow.

These BQs were chosen not only because they are relevant to the product, but also because they can be supported through a shared telemetry model. This makes them practical to implement within the current sprint and easier to justify during the viva.



### 1.3 Changes based on feedback from Sprint 1

Based on the feedback received in Sprint 1, we refined our original list of business questions to make them more precise, measurable, and aligned with the expected question types.

**Feedback received:**
- Several of our original BQs needed significant improvement.
- Some questions were too broad and difficult to answer directly with data.
- Some questions were not concise or precise enough.
- A few BQs were incorrectly classified by type.
- Some questions labeled as **Type 2** did not clearly provide direct value to the user.
- For example, questions such as *"What are the students' moving patterns around the campus?"* and *"Which type of student spends the most time on the app?"* were considered too difficult to answer meaningfully with the data we currently plan to collect.
- Likewise, *"How many users download the app per semester?"* was identified as a question that is not directly based on in-app telemetry and therefore does not fit well within our current analytics scope.

**Changes made:**
- We deprioritized BQs that were too general, not clearly answerable with telemetry, or too ambitious for the scope of Sprint 2.
- We prioritized questions that can be supported by concrete events such as searches, place views, route starts, route completions, and repeated feature usage.
- We reviewed the classification of the original questions and kept only those that better matched their intended type.
- We refined our final BQs so they can be implemented through the analytics pipeline and supported with real data collected from the application.

As a result, our final selected BQs are more realistic, more concise, and more implementable for Sprint 2.



### 1.4 BQ ownership by team member

Each team member implemented one BQ, as required.

| Team member | Assigned BQ | Responsibility |
|-------------|-------------|----------------|
| William Pollock | BQ6 | Feature usage tracking and long-term behavior |
| Nicolás Godoy | BQ4 | Place popularity and movement analysis |
| Daniel Reales | BQ10 | Underused flows and abandonment paths |

---

## 2. Analytics Pipeline

### 2.1 Pipeline overview

Our analytics pipeline captures user interactions in the mobile application, transforms them into structured events, stores them, and enables the analysis needed to answer the selected business questions.

The pipeline is composed of the following stages:

1. Event generation in the mobile app  
2. Event collection layer  
3. Event storage  
4. Processing and aggregation  
5. Dashboarding or analytics queries  



### 2.2 Event model

The following events were defined to support the selected BQs:

| Event name | Description | Main parameters |
|------------|-------------|-----------------|
| `screen_view` | Triggered when a view is opened | `screen_name`, `timestamp`, `user_id` |
| `search_submitted` | Triggered when a user performs a search | `query`, `timestamp`, `user_id` |
| `place_viewed` | Triggered when a place detail is opened | `place_id`, `category`, `timestamp` |
| `route_started` | Triggered when navigation begins | `origin`, `destination`, `timestamp` |
| `route_completed` | Triggered when a route finishes | `destination`, `duration`, `timestamp` |
| `quick_action_clicked` | Triggered when a quick action is selected | `action_type`, `timestamp` |
| `settings_sync_clicked` | Triggered when account sync starts | `provider`, `timestamp` |
| `flow_abandoned` | Triggered when a user leaves a tracked flow before completion | `flow_name`, `step`, `timestamp` |



### 2.3 Data flow

The following diagram shows the proposed analytics pipeline:

![data_flow](https://github.com/user-attachments/assets/8ea3ae4f-75de-4155-ae51-6e22bf9314a3)


**Flow description:**

- The mobile application emits telemetry events when users interact with the app.
- These events are sent to the analytics collection layer.
- The events are stored in a structured repository for later querying.
- Aggregations and transformations are used to answer the selected BQs.
- Results can be visualized in dashboards or summary reports.



### 2.4 Analytics rationale

This pipeline was selected because it is:

- **Simple enough** for Sprint 2 implementation
- **Scalable enough** to support additional BQs in future sprints
- **Modular**, since event generation is decoupled from event analysis
- **Aligned with our BQs**, because the tracked events directly support place popularity, feature usage, and abandonment analysis

We chose an event-based model because it is flexible and supports incremental expansion as new features are implemented.

---

## 3. Architectural Design

### 3.1 Architectural goals

The main architectural goals for Sprint 2 are:

- Support a modular mobile app structure
- Enable easy instrumentation of analytics events
- Separate UI, business logic, and data access
- Facilitate future backend and service integrations
- Support maintainability and testability



### 3.2 High-level architecture

The following diagram shows the high-level architecture of the solution:

![architecture](https://github.com/user-attachments/assets/172f680d-3e7a-4e29-b9ba-2fb5daf69d92)


**Description:**

The architecture includes:

- Kotlin Android application
- UI layer
- ViewModel or presentation logic
- Data repositories
- Analytics tracking component
- External services and backend integrations



### 3.3 Mobile architecture

The application follows a layered mobile architecture.

**Main layers:**
- **UI layer:** Compose screens and reusable components
- **Presentation layer:** state handling and user interaction logic
- **Domain / feature logic:** navigation rules, contextual decisions, and smart features
- **Data layer:** repositories, service adapters, analytics tracker, and external API connections


![mobile_architecture](https://github.com/user-attachments/assets/6157def8-c6c5-4b06-984c-de4c3cf03674)


### 3.4 Design patterns and tactics

The following patterns and tactics were used:

| Pattern / tactic | How it is used in the project | Why it is useful |
|------------------|-------------------------------|------------------|
| MVVM | Separation between UI and presentation logic | Improves maintainability and testability |
| Repository Pattern | Abstracts data sources and external services | Reduces coupling |
| Dependency Injection | Provides services such as analytics or repositories | Improves modularity |
| Observer / State pattern | UI reacts to state updates | Fits Compose-based interfaces |
| Layered Architecture | Separates responsibilities across layers | Improves clarity |
| Modularity | Independent features and screens | Easier team collaboration |
| Instrumentation by abstraction | Analytics is called through a tracking interface | Easier to replace or extend |


### 3.5 Rationale for architectural decisions

Our architectural decisions were guided by maintainability, modularity, and analytics integration.

- We selected **MVVM** because our app contains multiple views and stateful interactions.
- We used a **repository layer** to isolate data access and service integration concerns.
- We separated analytics tracking into its own component so telemetry can evolve without tightly coupling it to UI code.
- We kept the architecture simple enough for Sprint 2 while still allowing future expansion.

These decisions help us support the current sprint deliverable while creating a stronger foundation for future iterations of the application.

---

## 4. Implemented Features

### 4.1 Feature summary

The following features were implemented in Sprint 2:

| Feature | Description | Status |
|--------|-------------|--------|
| Search for buildings and rooms | Search by room or building name/code | Implemented |
| Campus map exploration | Visual exploration of campus places | Implemented |
| Location details | Displays selected place information | Implemented |
| Navigate to class | Shortcut from schedule to route or navigation | Implemented |
| Settings and account sync | Preference management and sync entry point | Implemented |
| Analytics tracking | Event collection for BQs | Implemented |



### 4.2 Required Sprint 2 functionalities

The sprint requires at least one functionality per platform for each of the following categories.

| Required category | Implemented functionality | Where it appears |
|-------------------|---------------------------|------------------|
| Sensor | User location / GPS in map navigation | Map view |
| Type 2 question | Place visit analysis through tracked location interactions | Map + Location details |
| Context aware | "Navigate to Class" based on current schedule and context | Home view |
| Smart feature | Recommended quick actions and navigation shortcuts | Home / Search |
| Authentication | Uniandes account sync | Settings view |
| External service | Calendar sync / backend / map service integration | Settings / Map |



### 4.3 Mapping between features, views and BQs

| View / feature | Related events | Supported BQ(s) |
|----------------|----------------|-----------------|
| Home / Navigate to Class | `screen_view`, `quick_action_clicked`, `route_started` | BQ6 |
| Search | `search_submitted`, `screen_view`, `place_viewed` | BQ6, BQ10 |
| Map | `screen_view`, `route_started`, `route_completed`, `place_viewed` | BQ4, BQ6 |
| Location details | `place_viewed`, `route_started` | BQ4 |
| Settings / Sync | `settings_sync_clicked`, `flow_abandoned` | BQ10 |

---

## 5. Implemented Views

This section documents the coded GUI that will be presented in the viva.

### 5.1 View summary

The following views were implemented in Kotlin:

1. Home view  
2. Search view  
3. Map view  
4. Location details view  
5. Settings view  
6. Favorites view



### 5.2 Home view

**Implemented by:** William Pollock

<img width="367" height="812" alt="image" src="https://github.com/user-attachments/assets/962c4066-3e05-4d98-97fb-91ca38b55a31" />

**Description:**

This view acts as the main entry point of the application and highlights the next relevant action for the user.

**Key elements:**
- Search bar
- Today’s schedule
- Navigate to Class shortcut
- Quick actions

**Why it matters:**
- Supports contextual behavior
- Encourages fast access to frequent tasks
- Contributes to feature usage analytics



### 5.3 Search view

**Implemented by:** William Pollock

<img width="365" height="807" alt="image" src="https://github.com/user-attachments/assets/cb314007-7c74-4414-8205-7ae679539466" />

**Description:**

Users can search for buildings, rooms, or services.

**Key elements:**
- Search field
- Results list
- Recent searches

**Why it matters:**
- Supports faster place discovery
- Generates important analytics events for search behavior
- Helps answer BQ6 and BQ10



### 5.4 Map view

**Implemented by:** Nicolás Godoy

<img width="373" height="816" alt="Captura de pantalla 2026-03-20 222656" src="https://github.com/user-attachments/assets/769d6fe6-23f2-4d45-bbff-215a153550ac" />

**Description:**

The map view allows users to explore campus visually and interact with relevant locations.

**Key elements:**
- Campus map
- Place markers
- Route initiation

**Why it matters:**
- Supports navigation and sensor-based functionality
- Helps answer place popularity questions
- Connects with external services



### 5.5 Location details view

**Implemented by:** Nicolás Godoy

<img width="363" height="810" alt="Captura de pantalla 2026-03-20 221927" src="https://github.com/user-attachments/assets/45c5f04f-ae0a-4f70-9218-afa21f455462" />

**Description:**

This view presents detailed information for a selected place.

**Key elements:**
- Place name
- Nearby points of interest
- Current class information
- Weekly calendar

**Why it matters:**
- Adds context to navigation choices
- Supports BQ4 through detailed place interactions



### 5.6 Settings view

**Implemented by:** Daniel Reales

<img width="364" height="809" alt="Captura de pantalla 2026-03-20 222139" src="https://github.com/user-attachments/assets/272f2461-268f-476b-9ba0-abacff1081cb" />

**Description:**

This screen allows the user to manage preferences and initiate account synchronization.

**Key elements:**
- Map preferences
- Accessibility options
- Language
- Uniandes account sync

**Why it matters:**
- Covers authentication-related functionality
- Supports context and personalization
- Helps track sync abandonment flows



### 5.7 Favorites view

**Implemented by:** Daniel Reales

<img width="364" height="810" alt="Captura de pantalla 2026-03-20 222110" src="https://github.com/user-attachments/assets/7106aa4d-718c-4dc1-a51f-13b2c37199b8" />

**Description:**

This view stores and displays frequently used places.

**Key elements:**
- Saved places
- Category filters
- Quick navigation buttons

**Why it matters:**
- Improves repeated user flows
- Can support future personalization and recommendations

---

## 6. Ethics Video and Kanban

### 6.1 Ethics Video Link

Link: https://youtu.be/ARszj7bimug

### 6.2 Kanban Board

We had to create a new project because Adrien is no longer taking the course and is the owner of this repo. Kanban for this sprint: https://github.com/users/danielrealesp/projects/1


