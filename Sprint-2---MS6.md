# IMPORTANT ANNOUNCEMENT!!!!!!!!!!
From now on, our group **(Group 37)** will consist of 3 members (we were originally 4):
- **Nicolás Godoy**
- **Daniel Reales**
- **William Pollock**

Also, the three of us will only work on 1 app: **Kotlin**

---

## Table of Contents
- [1. Value Proposition](#1-value-proposition)
- [2. UI/UX Design Decisions](#2-uiux-design-decisions)
- [3. UI Prototype](#3-ui-prototype)
- [4. Navigational Patterns](#4-navigational-patterns)

---

## 1. Value Proposition

### 1.1 Problem being addressed
Many users struggle to navigate campus efficiently because:
- Building codes (ML, SD, etc.) are hard to interpret
- Generic maps do not show internal campus paths or entrances
- Essential places (bathrooms, coffee, study areas) are not easy to find quickly
- Visitors often do not have a Uniandes account, so existing tools are not useful for them

### 1.2 Existing alternatives
Current alternatives include:
- Asking other students, monis, or staff
- Using generic map apps (such as Google Maps)
- Reading physical signs
- Relying on word of mouth

### 1.3 Why current alternatives are not enough
These alternatives are often:
- Slow and stressful
- Inaccurate for internal campus routes
- Not personalized to campus-specific needs
- Not designed for visitors or first-time users

### 1.4 What makes our solution different
Our solution is different because it is:
- **Campus-specific**: it understands buildings, room codes, entrances, and internal paths
- **Visitor-friendly**: it supports people without a Uniandes account
- **Task-oriented**: it supports both direct navigation and quick discovery of useful services
- **Context-aware**: it can support orientation, events, class movement, and essential service discovery
- **Expandable**: it can later support analytics for campus services without depending on invasive tracking

### 1.5 Value proposition statement
Our app helps visitors and students move around campus with less stress by providing clear, campus-aware navigation, understandable building information, and quick access to essential places, in a way that generic map tools cannot.

---

## 2. UI/UX Design Decisions

### 2.1 Colour palette and rationale
Our colour palette is designed to balance **clarity, accessibility, and institutional familiarity**.

**Proposed palette**

<img width="1000" height="600" alt="Color Palette for App" src="https://github.com/user-attachments/assets/885e427c-09ac-4537-8cfd-45751ac6cfa2" />

- **Dim Grey - `#7A7265`**  
  Used for secondary backgrounds, subtle containers, and supporting UI elements.
- **Graphite - `#433E3F`**  
  Used for dark surfaces, text emphasis, and interface contrast.
- **Onyx - `#0C1713`**  
  Used for strong contrast areas, important headers, and high-priority visual anchors.
- **White - `#FEFFFE`**  
  Used as the primary light background to keep screens clean, readable, and uncluttered.
- **Sunbeam Yellow - `#FEED00`**  
  Used to represent the university's colors.

**Rationale**
- The combination of **white** and **dark neutral tones** helps the interface stay readable and visually stable while the user is moving or under time pressure.
- **`#433E3F`** and **`#0C1713`** provide strong contrast for text, navigation controls, and important interface boundaries.
- **`#7A7265`** softens the UI and helps secondary sections feel calm and not visually aggressive.
- The palette keeps the app visually distinct while remaining practical for a functional, map-centered product.
- **`#FEED00`** gives the student a sense of familiarity due to the fact that it's the exact same color the university uses for its logo and other icons.

### 2.2 Fonts
We selected fonts that prioritize legibility on mobile devices.

**Proposed font direction**
- **Primary font:** a clean sans-serif font for readability
- **Use cases:**
  - Larger bold headings for screen titles
  - Medium-weight labels for actions and categories
  - Simple regular-weight body text for route details and descriptions

**Rationale**
- The app is used while moving, often under time pressure
- Users need to scan information quickly
- A clean sans-serif style improves readability in search bars, buttons, and route instructions

**The following are some of the sans-serif fonts we're currently looking at (using Google Fonts):**

<img width="1198" height="160" alt="image" src="https://github.com/user-attachments/assets/8dcd979d-0ec2-4f0a-a2ca-5b971c724e90" />

<img width="1207" height="147" alt="image" src="https://github.com/user-attachments/assets/f48ba766-0442-4bf8-8c8d-81a73efb924c" />

<img width="1208" height="156" alt="image" src="https://github.com/user-attachments/assets/71eb080b-b7c3-4199-b18c-0b755d6bf1e4" />


### 2.3 Icons and images
We use icons to reduce friction and support quick recognition.

**Key icon categories**

- **App launcher icon (Adaptive Icon):** the main app identity shown on the home screen. We plan to use a simple, high-contrast mark derived from the Uniandes-inspired palette.
- **Action icons (App bar / contextual actions):** search, filter, favorites/saved places, settings.
- **Navigation icons:** bottom navigation or tab icons for key sections (Map, Search/Discover, Saved, Info).
- **Map markers and POI category icons:** building, entrances, bathrooms, coffee/food, study areas, accessibility-related services, and event points.
- **State icons:** route status (walking, stairs, accessible route), open/closed (if available), warnings/notes.

**Rationale**

- Icons reduce cognitive load and make the UI scannable under time pressure.
- A consistent icon set improves learnability: users can reuse the same mental model across screens.
- For a map-centered experience, recognizable markers and categories are essential for quick discovery.

Just like with the fonts, we will use **Google Fonts** to find icons that we can import into Android Studio (we haven't decided the ones we're going to pick):

<img width="1323" height="402" alt="image" src="https://github.com/user-attachments/assets/a0ab9b20-6c4f-4d71-ab7c-de6f4b7c2e2a" />

---

## 3. UI Prototype

---

## 4. Navigational Patterns
