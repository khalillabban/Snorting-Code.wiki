# Technical Decisions & Architecture

This document outlines the technical choices made for the MVP, including evaluated alternatives and final decisions.

---

## 1. Mobile Framework

### Candidates Considered

**React Native + Expo**
- **Pros**
  - Single codebase for iOS and Android
  - Fast development and iteration with Expo tooling
  - Strong ecosystem for maps, location, storage, and UI components
- **Cons**
  - Advanced native features (e.g., precise indoor positioning) may require custom native modules or ejecting from Expo

**Flutter**
- **Pros**
  - Good performance
  - Consistent UI across platforms
- **Cons**
  - Requires learning Dart
  - Less team familiarity

**Native iOS / Android (Swift / Kotlin)**
- **Pros**
  - Full access to native APIs
  - Best possible performance
- **Cons**
  - Two separate codebases
  - Higher development and maintenance effort

### Decision
React Native + Expo was selected to maximize development speed and maintainability while staying within the project scope and team experience.

---

## 2. Mapping & Map Rendering

### Candidates Considered

**react-native-maps (Google Maps / Apple Maps)**
- **Pros**
  - Widely used and well documented
  - Supports markers, polylines, and overlays
  - Suitable for outdoor maps and POI visualization
- **Cons**
  - No built-in indoor navigation
  - Limited advanced styling and offline support

**Mapbox**
- **Pros**
  - Advanced styling
  - Strong offline support
- **Cons**
  - Higher setup complexity
  - Licensing considerations
  - Less straightforward Expo integration

**Leaflet (via WebView)**
- **Pros**
  - Simple and flexible
- **Cons**
  - Performance and UX limitations on mobile

### Decision
react-native-maps is used for the MVP. Mapbox was evaluated but deemed unnecessary for current requirements.

---

## 3. Location Services

### Candidates Considered

**expo-location**
- **Pros**
  - Seamless Expo integration
  - Clean permission handling
  - Adequate for outdoor positioning
- **Cons**
  - Limited GPS accuracy indoors

**react-native-geolocation-service**
- **Pros**
  - Greater control in bare React Native projects
- **Cons**
  - Requires native configuration

### Decision
expo-location is sufficient for the MVP. Indoor navigation relies on building context rather than real-time indoor positioning.

---

## 4. Outdoor Directions & Shuttle Support (Feature #2)

### Candidates Considered

**Google Directions API**
- **Pros**
  - Reliable routing for walking and transit
  - Well documented and widely used
  - Transit mode can include shuttle routes when available
- **Cons**
  - API quotas and potential costs
  - Requires network connectivity

**Mapbox Directions API**
- **Pros**
  - Tight integration with Mapbox
- **Cons**
  - Locks the project into the Mapbox ecosystem

**Open-source Routing Engines (OSRM, OpenRouteService)**
- **Pros**
  - Open alternatives with greater control
- **Cons**
  - Hosting and maintenance overhead

### Decision
Google Directions API is used for outdoor routing. Shuttle routes are treated as part of Google’s transit results, avoiding custom shuttle datasets.

---

## 5. Indoor Routing & Accessibility (Feature #4)

Indoor navigation requires both an indoor map representation and a routing algorithm.

### Indoor Map Representation

**Custom JSON Graph (Nodes & Edges per Floor)**
- **Pros**
  - Simple and transparent
  - Easy to annotate accessibility features
  - Well suited for a campus-scale MVP
- **Cons**
  - Manual creation and maintenance

**GeoJSON-based Indoor Maps**
- **Pros**
  - Suitable for visualization
- **Cons**
  - Requires graph conversion for routing

**Indoor Mapping Standards (e.g., IndoorGML)**
- **Pros**
  - Industry standard
- **Cons**
  - Too complex for a course project

### Routing Algorithms

**Client-side Dijkstra / A\***
- **Pros**
  - No backend required
  - Easy to demonstrate and reason about
  - Suitable for building-scale graphs
- **Cons**
  - Requires careful implementation

**JavaScript Graph Libraries**
- **Pros**
  - Reduces custom algorithm code
- **Cons**
  - Accessibility constraints still require custom logic

**Backend Routing (Python + NetworkX)**
- **Pros**
  - Clear academic model
- **Cons**
  - Requires backend infrastructure

### Decision
The MVP uses client-side shortest-path routing (A* or Dijkstra) on a bundled indoor graph. Backend routing is documented as a future enhancement.

---

## 6. Calendar Integration (Feature #3)

### Candidates Considered

**Google Calendar API**
- **Pros**
  - Stable and well supported
  - Widely used by students
  - Meets project requirements
- **Cons**
  - OAuth permission flow may deter some users

**Device-native Calendar Access**
- **Pros**
  - No external dependency
- **Cons**
  - Platform inconsistencies

**Concordia Open Data API**
- **Pros**
  - Campus-specific
- **Cons**
  - Limited per-user schedule access
  - Reliability concerns

### Decision
Google Calendar API is used as the sole calendar integration for the MVP.

---

## 7. Local Storage & Data Persistence

### Candidates Considered

**AsyncStorage**
- **Pros**
  - Simple key-value storage
  - Suitable for preferences and small caches
- **Cons**
  - Not ideal for large datasets

**SQLite (expo-sqlite)**
- **Pros**
  - Structured data and querying
- **Cons**
  - Additional setup complexity

**Realm**
- **Pros**
  - High performance local database
- **Cons**
  - Additional dependency and learning curve

### Decision
The MVP uses bundled JSON files for campus data and AsyncStorage for user preferences. SQLite remains a future option.

---

## 8. Backend (Optional)

### Candidates Considered

**No Backend**
- **Pros**
  - Simplest architecture
  - Aligns with MVP and course scope
- **Cons**
  - Data updates require app redeployment

**Django + DRF**
- **Pros**
  - Structured backend with admin tools
- **Cons**
  - Additional complexity

**Node.js (Express / NestJS)**
- **Pros**
  - JavaScript end-to-end
- **Cons**
  - Less built-in admin tooling

### Decision
No backend is required for the MVP. Backend options are documented as future extensions.

---

## 9. Authentication (Optional)

### Candidates Considered

**No Authentication**
- **Pros**
  - Simplest approach
- **Cons**
  - No cross-device sync

**Google Sign-In**
- **Pros**
  - Already required for calendar access
- **Cons**
  - Limited to Google users

**Firebase Auth**
- **Pros**
  - Fast integration
- **Cons**
  - Vendor lock-in

### Decision
Authentication is optional. Google OAuth is used only for calendar access.

---

## 10. UI Component Library

### Candidates Considered

**React Native Paper**
- Material Design components
- Good theming support

**NativeBase**
- Large component set
- Heavier and more opinionated

**Tamagui**
- Design-system focused
- Steeper learning curve

### Decision
React Native Paper is chosen for speed and consistency.

---

## 11. Testing Strategy

**Unit & Component Testing**
- Jest
- React Native Testing Library

**End-to-End Testing**
- Maestro

### Decision
Jest is used for unit testing, and Maestro is used for E2E testing of core user flows.

---

## Design Patterns Used

- **Strategy Pattern**  
  Used for routing and transportation modes (walking, car, transit, shuttle, accessible).

- **Facade Pattern**  
  Abstracts access to campus data (JSON, storage, future backend).

- **Adapter Pattern**  
  Normalizes Google Calendar events into app-specific models.

- **Repository Pattern**  
  Encapsulates data access for buildings, POIs, and indoor graphs.

- **MVVM-style Separation**  
  Improves maintainability and allows parallel team development.
