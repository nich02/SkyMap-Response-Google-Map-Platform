# SkyMap Response — AI-Driven Flood Risk & Response Information System

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-Node.js-000000?logo=express&logoColor=white)
![Google Maps Platform](https://img.shields.io/badge/Google%20Maps%20Platform-6%20APIs-4285F4?logo=googlemaps&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini%20API-Command%20Copilot-1d6b57)

> **Dynamic, elevation-weighted flood triage, upstream-to-downstream runoff modeling, traffic-aware rescue routing, and a live telemetry-grounded AI Command Copilot — built for any city or catchment basin.**

---

## The Problem

During rapid-onset urban flash floods, emergency dispatchers and disaster-response teams face critical operational blind spots:
* **Fragmented telemetry:** Precipitation forecasts, ground elevation, road conditions, and shelter locations live in disconnected tools.
* **Flat risk assessments:** Rainfall volume alone ignores topography—low-lying basins accumulate runoff far faster than highland zones, yet static maps miss **upstream-to-downstream surge cascades**.
* **Delayed, manual coordination:** Under pressure, dispatchers struggle to quickly rank vulnerable neighborhoods, identify high-ground staging facilities, compute traffic-aware evacuation routes, and issue clear **bilingual (English/Kiswahili) alerts**.
* **Field connectivity constraints:** Emergency dashboards often fail or burn API quotas when repeatedly querying geocoding services in unstable conditions.

---

## The Solution

**SkyMap Response** unifies six **Google Maps Platform APIs** with a client-side hydrological risk engine and a server-side **Gemini AI Command Copilot** inside a single, responsive command workspace.

It enables response teams to:
1. **Monitor any city globally** via Places API autocomplete, load the built-in **Nairobi 39-Zone Preset**, or import custom neighborhoods via **CSV upload**.
2. **Quantify terrain-weighted flood risk** by combining ground elevation (`ElevationService`) with live or simulated rainfall telemetry (`Weather API`).
3. **Anticipate downstream cascades** using directional runoff flow vectors and **1–3 hour Upstream Surge Domino Alerts**.
4. **Dispatch smarter** by surfacing high-ground staging sites (`hospital`, `school`, `stadium`, `community_center` within 6.5 km), computing **traffic-aware rescue routes**, and exporting **WhatsApp/SMS dispatch briefs**.
5. **Collaborate with AI grounded in live state** via an Express-proxied **Gemini Command Copilot** (`POST /api/copilot`) that drafts tactical routing plans and English/Kiswahili community advisories directly from active zone telemetry.

#### This Google Maps Platform can be accessed and tried using this AI Studio Link: https://skymap-response.ai.studio/
<img width="699" height="481" alt="image" src="https://github.com/user-attachments/assets/b6c735c6-1223-4475-bad3-2e7bc9a9b0d3" />
---

## System Architecture & 6-Stage Data Pipeline

```text
Stage 1: Region & Zone Input
   Places API (New) Autocomplete | Nairobi 39 Preset | Custom CSV Upload
   + Geocoding REST API with 30-day localStorage cache
                     │
                     ▼
Stage 2: Topographic Elevation
   Batched ElevationService (100 pts/req) → Ground Elevation (m)
   → Relative Terrain Vulnerability Multiplier (M_terrain)
                     │
                     ▼
Stage 3: Precipitation Telemetry (Toggle)
   Live Google Weather API (currentConditions, 24h forecast, publicAlerts)
   OR Spatial Convective Storm Simulation Engine (simulationEngine.ts)
                     │
                     ▼
Stage 4: Hydrological Risk & Runoff Engine
   Computes Flood Risk Score → Triage (Immediate Rescue / Pre-Stage / Normal)
   → Suggested Dispatch Zone (Light Green) + 1–3h Upstream Surge Domino Alerts
                     │
                     ▼
Stage 5: Rescue Dispatch & Routing
   Places API (New) High-Ground Shelters (6.5 km) → Ranked by elevation advantage
   → Routes API (TRAFFIC_AWARE) Polyline + WhatsApp/SMS Dispatch Brief
                     │
                     ▼
Stage 6: AI Command Copilot
   Express Proxy (POST /api/copilot) → Injects live telemetry JSON
   → Gemini model (gemini-4-hydrogen) → Tactical routing & English/Kiswahili alerts
```

### Four-Layer Structural Separation

| Layer | Key Files / Modules | Core Engineering Responsibility |
| :--- | :--- | :--- |
| **Server Proxy** | `server.ts` | Express HTTP server (port `3000`), `POST /api/copilot` Gemini proxy, `GET /api/article-pdf` download route, and Vite dev middleware / static `dist/` serving. |
| **App Orchestration** | `src/App.tsx` | Manages `APIProvider`, `activeTab` (`map \| charts \| about`), `isCopilotOpen`, weather mode state, route calculation, and `gmp-quota-exceeded` handling. |
| **Command UI** | `TopCommandBar.tsx`, `CommandMap.tsx`, `TriageSidebar.tsx`, `RescueActionDrawer.tsx` | Blue navigation bar, light-mode rounded map with region boundary polygon, pulsing hazard markers, light-green Suggested Dispatch highlight, staging list, and WhatsApp/SMS brief copy. |
| **Analytics & AI** | `HydrologyCharts.tsx`, `CommandCopilot.tsx`, `AboutPage.tsx`, `CsvUploadModal.tsx` | SVG QPF and elevation scatter charts, live-context AI chat drawer, alert classification reference, and CSV geocode importer. |
| **Domain & Services** | `googleMapsServices.ts`, `simulationEngine.ts`, `riskEngine.ts`, `boundary.ts`, `storage.ts` | Google Maps Platform SDK/REST clients, Gaussian convective storm simulation, terrain multipliers, convex hull boundary calculation, and 30-day TTL caching. |

<img width="706" height="439" alt="image" src="https://github.com/user-attachments/assets/c0a9579b-7309-41e0-be87-ad6a6d2e0075" />
---

## Hydrological Algorithms & Triage Classification

Each monitored zone is scored continuously using elevation-weighted precipitation risk:

```text
M_terrain  = clamp(0.75, 1.85, 1.0 + (Mean_Elev_m - Zone_Elev_m) / 110)

Risk_Score = round(Probability_% × Effective_QPF_mm × M_terrain × Custom_Weight)
```

Where `Effective_QPF_mm = currentQpfMm > 0 ? currentQpfMm : forecast24hQpfMm × 0.45`.

### Alert Classification Thresholds

| Level | Trigger Condition | Operational Action |
| :--- | :--- | :--- |
| **Immediate Rescue** | `Risk_Score ≥ 1200` or `HEAVY_RAIN ≥ 14.0 mm` | Active flash-flooding or severe inundation risk requiring immediate swift-water dispatch. |
| **Pre-Stage Team** | `Risk_Score 420–1199` or `24h QPF ≥ 18.0 mm` or active upstream surge | Steady-to-heavy rainfall; pre-stage rescue teams and sandbags nearby. |
| **Normal** | `Risk_Score < 420` (`< 4.5 mm` current QPF) | Stable drainage capacity; continue routine monitoring for upstream catchment changes. |

* **Runoff Flow Vectors:** Directional edges link higher-elevation source zones to up to **2 downstream basins** within **16 km** having at least an **18 m elevation drop**, driving **1–3 hour Upstream Surge Domino Alerts**.
* **Suggested Dispatch Zone:** The single highest-priority zone requiring immediate response is automatically highlighted in **light green** across the map, sidebar, and analytics views.

---

## Google Maps Platform & API Resilience

| Service / Layer | Implementation Details | Resilience & Attribution |
| :--- | :--- | :--- |
| **Maps JS + Places API (New)** | `AutocompleteSuggestion`, `Place.searchByText`, `Place.searchNearby` (6.5 km shelter lookup), Polygon boundary, Polyline vectors. | `internalUsageAttributionIds: ['gmp_mcp_codeassist_v1_aistudio']` |
| **Elevation + Geocoding** | Batched `ElevationService` (100 pts/req); Geocoding REST API biased by viewport bounds. | 30-day `localStorage` cache (`floodwatch_geocode_cache_v1`) + Places fallback. |
| **Weather + Routes API** | `currentConditions`, `forecast/days`, `publicAlerts` (`CONCURRENCY=6`); `Route.computeRoutes` (`TRAFFIC_AWARE`). | `X-Goog-Maps-Solution-ID` header; quota event listener triggers UI alert. |
| **Express + Gemini AI** | `POST /api/copilot` passes live region/zone/route JSON telemetry to `@google/genai` (`gemini-4-hydrogen`). | `GEMINI_API_KEY` isolated strictly server-side; handles `403/429/503` gracefully. |

---

## Key Interface Views

* **Command Map & Triage Workspace:** Interactive map with region boundary polygon, pulsing hazard markers, toggleable Runoff Flow Vectors, Upstream Surge Domino Alert banner, light-green Suggested Dispatch Zone card, and live Command Copilot drawer.
* **Rescue Action Drawer & Live Dispatch Route:** High-ground staging markers (`H`, `C`),

