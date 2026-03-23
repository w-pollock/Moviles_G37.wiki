## Table of Contents

- [1. Value Proposition](#1-value-proposition)
- [2. UI/UX Design Decisions](#2-uiux-design-decisions)
- [3. Navigation patterns](#3-navigation-patterns)
- [4. Native UI Prototype](#4-native-ui-prototype)

---

## 1. Value Proposition

### 1.1 Problem being addressed

Many users struggle to navigate campus efficiently because:

- Building codes (ML, SD, etc.) are hard to interpret
- Generic maps do not show internal campus paths or entrances
- Essential places (bathrooms, coffee, study areas) are not easy to find quickly
- Visitors often do not have a Uniandes account, so existing tools are not useful for them

---

### 1.2 Existing alternatives

Current alternatives include:

- Asking other students, monis, or staff
- Using generic map apps (such as Google Maps)
- Reading physical signs
- Relying on word of mouth

---

### 1.3 Why current alternatives are not enough

These alternatives are often:

- Slow and stressful
- Inaccurate for internal campus routes
- Not personalized to campus-specific needs
- Not designed for visitors or first-time users

---

### 1.4 What makes our solution different

Our solution is different because it is:

- **Campus-specific:** it understands buildings, room codes, entrances, and internal paths
- **Visitor-friendly:** it supports people without a Uniandes account
- **Task-oriented:** it supports both direct navigation and quick discovery of useful services
- **Context-aware:** it can support orientation, events, class movement, and essential service discovery
- **Expandable:** it can later support analytics for campus services without depending on invasive tracking

---

### 1.5 Value proposition statement

Our app helps visitors and students move around campus with less stress by providing clear, campus-aware navigation, understandable building information, and quick access to essential places, in a way that generic map tools cannot.

---

### 1.6 Smart features value

Our application includes smart features that improve how users interact with campus navigation.

These features generate value by:

- **Smart search:** Users can search buildings, rooms, or services without needing to know internal building codes.
- **Relevant suggestions:** The system can recommend nearby useful locations such as bathrooms, coffee shops, or study spaces.
- **Faster discovery:** Instead of manually exploring the map, users receive prioritized results based on their needs.
- **Reduced cognitive effort:** Smart features simplify decision-making when navigating complex campus environments.

These capabilities make campus navigation faster, easier, and less stressful.

---

### 1.7 CAS features value

Our solution incorporates context-aware system (CAS) principles to enhance the user experience.

These features generate value through:

- **Location awareness:** The app adapts its suggestions depending on the user's position on campus.
- **Situation awareness:** When users are moving between classes, the app prioritizes fast routes and essential information.
- **Environmental awareness:** Nearby services and facilities can be highlighted automatically.
- **Future integration possibilities:** The system could incorporate events or academic schedules to improve navigation guidance.

By using contextual information, the system provides more relevant assistance and improves overall usability.

---

## 2. UI/UX Design Decisions

### 2.1 Colour palette and rationale

Our colour palette is designed to balance **clarity, accessibility, and institutional familiarity**.

The palette combines neutral tones with the Uniandes yellow to create visual hierarchy while maintaining readability.

| Color | HEX | Purpose |
|------|------|------|
| Dim Grey | #7A7265 | Background surfaces |
| Graphite | #433E3F | Text and UI contrast |
| Onyx | #0C1713 | Strong contrast areas |
| White | #FEFFFE | Primary background |
| Sunbeam Yellow | #FEED00 | Represent university colors |

<img width="1000" height="600" alt="Color Palette for App" src="https://github.com/user-attachments/assets/885e427c-09ac-4537-8cfd-45751ac6cfa2" />

---

### 2.2 Typography

The application uses **sans-serif fonts from Google Fonts** to ensure readability on mobile devices.

Candidate fonts include:

- DM Sans
- Cabin
- Urbanist

These fonts were selected because they:

- Maintain readability on small screens
- Are widely used in mobile interfaces
- Provide a modern and minimal design style

The final font selection will be based on usability testing during the prototype stage.

---

### 2.3 Icons

The application uses icons from **Google Material Icons**, which integrate easily with Android Studio.

Examples of icons used include:

- Search
- Home
- Menu
- Settings
- Favorite
- Navigation arrows

Material icons ensure consistency with Android design standards.

---

###  2.4 Images and illustrations

The application will use simple visual elements to support navigation, such as:

- Building markers
- Service category icons

All images follow a **minimal and flat design style** to maintain visual clarity and reduce clutter.

---

## 3. Navigation patterns

The application follows common mobile navigation patterns to improve usability.

**Bottom navigation**

Primary sections of the app are accessible through a bottom navigation bar:

- Home
- Search
- Map
- Favorites

**Search-based navigation**

Users can search buildings, classrooms, or services directly.

**Map-based exploration**

Users can explore the campus visually and select locations directly on the map.

**Task shortcuts**

Quick buttons help users access common needs such as food, bathrooms, and study spaces.

These navigation patterns reduce the learning curve for new users.

---

## 4. Native UI Prototype

Based on the UI/UX design decisions defined previously, we implemented 6 mockups. We were originally implementing a native prototype with 6 views, but based on the following Teams announcement we have permission to do mockups for this week:

<img width="1135" height="447" alt="image" src="https://github.com/user-attachments/assets/313c3ec3-3db7-418d-bb42-a39b9d3b380f" />

Since our group has **3 members**, we implemented **6 views**.

[Figma Link 1](https://www.figma.com/design/Sh8q0hpTY4frvoER026u6p/MS7?node-id=13-2&t=SJX2e3gvLpLApJzv-1)<br>
[Figma Link 2](https://www.figma.com/design/mfFQRYaZTdoMJtLYaXY83V/MS7-2?node-id=2002-21&t=9zuXuDPfSDcAnXqK-1)

---

### 4.1 Implemented views

The following views were implemented:

1. Home view  
2. Search view  
3. Map view  
4. Location details view  
5. Favorites view  
6. Settings view

Each view applies the design system defined earlier (color palette, typography, icons, and layout principles).

---

### 4.2 Home view -  William Pollock

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/12783dc9-f0ef-4f7f-8981-6582bc9229c8" />

Description:

This view provides quick access to the main features of the application.

Key elements:

- Search bar
- Quick access buttons for essential services
- Map shortcut
- Navigation menu

---

### 4.3 Search view - William Pollock

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/fcb80850-4376-43c7-926b-5764cbaa0a93" />


Description:

Users can search for buildings, classrooms, or campus services.

Key elements:

- Search field
- Results list
- Navigation shortcut

---

### 4.4 Map view - Nicolás Godoy

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/bea2209f-a909-407a-96fb-8c1f2d6a7ffc" />

Description:

The map view allows users to explore the campus visually and identify locations.

Key elements:

- Campus map
- Location markers

---

### 4.5 Location details view - Nicolás Godoy

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/cc1e8293-a053-47b0-8c7f-2e24e4e1079a" />

Description:

This view displays detailed information about a selected location.

Key elements:

- Location name
- Description
- Nearby services

---

### 4.6 Favorites view - Daniel Reales

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/04f7325d-cb43-49a1-b1d9-5d35458cf4c6" />


Description:

Users can save frequently visited locations for quick access.

Key elements:

- List of saved places
- Quick navigation buttons

---

### 4.7 Settings view - Daniel Reales

<img width="352" height="785" alt="image" src="https://github.com/user-attachments/assets/abfd37cf-ef2e-4760-925d-b3407ca5e7d2" />

Description:

The settings screen allows users to customize basic preferences.

Key elements:

- Notification settings
- Account preferences