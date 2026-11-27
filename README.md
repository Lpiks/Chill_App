# LpiksFlow (CineDZ) — Distributed Media Streaming & Synchronized Watch Party Platform

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React_Native_Expo_57-000000?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/Backend-Node.js_Express_5-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Database-MongoDB_Mongoose_9-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Scraping-Puppeteer_Stealth-323330?style=for-the-badge&logo=puppeteer&logoColor=white" alt="Puppeteer" />
  <img src="https://img.shields.io/badge/Real--Time-Socket.io_WebSockets-010101?style=for-the-badge&logo=socket.io&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/Performance-Shopify_FlashList-7AB55C?style=for-the-badge&logo=shopify&logoColor=white" alt="FlashList" />
</p>

---

## Executive Summary

**LpiksFlow (CineDZ)** is an end-to-end, production-grade media streaming and social watch party ecosystem. It combines an **Expo 57 (React Native)** cross-platform mobile client with a high-throughput **Node.js/Express 5** backend powered by autonomous headless video stream extractors, automated subtitle pipelines, and sub-second WebSocket room synchronization.

Designed to overcome provider fragmentation and unstable third-party video hosts, LpiksFlow implements an automated **Puppeteer Stealth stream resolution engine** that dynamically bypasses ad-injectors and anti-bot challenges to serve direct, high-bitrate media streams to client players with zero playback latency.

---

## System Architecture

```mermaid
flowchart TD
    subgraph MobileClient["📱 Mobile Client (React Native • Expo 57)"]
        UI["Expo Router (File-based Routing)"]
        List["Shopify FlashList (60 FPS Native Lists)"]
        Cache["TanStack React Query v5 (Optimistic State)"]
        Player["Expo Video / Audio Player Engine"]
        Bio["Biometric Auth (FaceID / Fingerprint)"]
    end

    subgraph RealTime["⚡ Real-Time Engine (Socket.io)"]
        Sync["Room State Machine (Play / Pause / Seek Sync)"]
        Chat["Low-Latency Watch Party In-Room Chat"]
        DM["Direct Messaging & Social Presence"]
    end

    subgraph APIGateway["🛡️ API Gateway (Express 5 & Helmet)"]
        Auth["JWT Auth (Bcrypt, Refresh Tokens)"]
        Catalog["Catalog Aggregator & Search"]
        Social["Social Graph (Friends, Activity Feed, Watchlists)"]
        Cron["Node-Cron Trending Media Worker"]
    end

    subgraph StreamEngine["🕵️ Headless Stream Extractor Pipeline"]
        Puppeteer["Puppeteer Extra (Stealth Plugin)"]
        Adblock["Adblocker Engine (Resource Dropper)"]
        Fallback["Multi-Provider Fallback Resolver"]
        Subs["OpenSubtitles API + In-Memory Zip Parser"]
    end

    subgraph StorageLayer["💾 Persistence & Delivery Infrastructure"]
        MongoDB[("MongoDB Atlas (Mongoose 9)")]
        Cloudinary["Cloudinary Media CDN (Jimp Optimization)"]
        Push["Expo Server SDK (Native Push Notifications)"]
    end

    MobileClient <-->|REST API (HTTPS)| APIGateway
    MobileClient <-->|WebSockets (WSS)| RealTime
    APIGateway --> StreamEngine
    APIGateway <--> StorageLayer
    RealTime <--> StorageLayer
```

---

## Key Engineering Highlights

### 1. Stealth Headless Stream Extraction Pipeline
* **Autonomous Resolution:** Uses `puppeteer-extra-plugin-stealth` combined with `puppeteer-extra-plugin-adblocker` to intercept obfuscated video hosts, strip popup scripts/miners, and extract clean direct HLS (`.m3u8`) and MP4 video manifests.
* **Failover Orchestration:** Implements an automated multi-provider fallback hierarchy (`test_extractor.js`, `test_stream.js`). If a provider degrades or rate-limits, the engine seamlessly switches to alternative resolvers without user interruption.
* **Cache Acceleration:** In-memory stream caching with proactive TTL invalidation to prevent redundant browser invocations on popular titles.

### 2. Sub-Second Synchronized Watch Parties
* **Socket.io State Synchronization:** Bi-directional room state machine (`party/[roomId].tsx`) that broadcasts millisecond-accurate playback timestamps across all connected peers.
* **Jitter & Drift Compensation:** Automatically re-aligns client players when network latency causes a peer to drift beyond a 500ms playback delta.
* **Integrated Party Chat:** Low-latency in-room chat and dynamic peer presence indicators running over dedicated WebSocket namespaces.

### 3. 60 FPS Mobile Performance Architecture
* **Virtualization via Shopify FlashList:** Replaces legacy React Native FlatLists with `@shopify/flash-list` across catalog feeds and search grids, guaranteeing smooth 60 FPS scrolling with zero frame drops on low-end devices.
* **Server State Management:** Powered by `@tanstack/react-query` with optimistic cache updates, automatic background re-fetching, and offline resilience via `@react-native-async-storage/async-storage`.
* **Hardware Biometrics:** Native device security using `expo-local-authentication` allowing fingerprint and FaceID app lock.

### 4. Automated Multi-Language Subtitle Ingestion
* **Real-time Subtitle Pipeline:** Integrates with `opensubtitles-api` to fetch, unpack (`adm-zip`), sanitize, and convert external subtitle archives into WebVTT on-the-fly, synchronized directly into the mobile video player.

---

## Monorepo Layout

```text
Chill_App/
├── App/                         # Cross-Platform Mobile Client (Expo 57)
│   ├── app/                     # File-based routes (Expo Router)
│   │   ├── (auth)/              # Login, Register, Welcome flows
│   │   ├── (tabs)/              # Home, Search, Feed, Watchlist, Profile
│   │   ├── movie/[id].tsx       # Movie details & streaming entry
│   │   ├── tv/[id].tsx          # TV series & season/episode browser
│   │   ├── watch/[id].tsx       # High-performance video player
│   │   ├── party/[roomId].tsx   # Real-time synchronized watch party
│   │   └── dm/[convId].tsx      # Direct messaging room
│   ├── components/              # Atomic UI components, BottomSheets, FlashLists
│   └── package.json             # Mobile client dependencies
│
├── Server/                      # Scalable Microservice Backend (Express 5)
│   ├── middleware/              # JWT validation, error handlers, rate limiters
│   ├── models/                  # Mongoose 9 Schemas (User, Room, Message, Post)
│   ├── routes/                  # REST endpoints (auth, stream, subtitles, party)
│   ├── utils/                   # Stream extractors, trending Cron jobs, Cloudinary
│   ├── index.js                 # HTTP + WebSocket entrypoint
│   └── package.json             # Backend dependencies
│
├── admin/                       # Administration cockpit & telemetry dashboard
├── tv_app_blueprint.md          # Architectural spec for Android TV & Apple TV expansion
└── package.json                 # Root monorepo orchestration
```

---

## API Specifications

### Core REST Endpoints

| Method | Endpoint | Description | Auth Required |
|:---|:---|:---|:---:|
| `POST` | `/api/auth/register` | Create account with encrypted password (Bcrypt) | No |
| `POST` | `/api/auth/login` | Authenticate and issue JSON Web Token (JWT) | No |
| `GET` | `/api/browsing/trending` | Fetch trending movies & series (Cron-cached) | Yes |
| `GET` | `/api/browsing/search` | Search titles with genre, year, and rating filters | Yes |
| `POST` | `/api/stream/resolve` | Trigger Puppeteer stealth extractor for direct stream URL | Yes |
| `GET` | `/api/subtitles/:id` | Fetch and unpack WebVTT subtitles via OpenSubtitles | Yes |
| `POST` | `/api/party/create` | Instantiate a new real-time Watch Party room | Yes |
| `GET` | `/api/progress` | Fetch user playback timestamp & resume positions | Yes |

### WebSocket Events (`Socket.io`)

| Event Name | Direction | Payload | Description |
|:---|:---|:---|:---|
| `join-room` | Client ➔ Server | `{ roomId, userId }` | Connect user to synchronized watch party |
| `party-play` | Client ➔ Server | `{ roomId, timestamp }` | Broadcast playback start command |
| `party-pause` | Client ➔ Server | `{ roomId, timestamp }` | Broadcast playback pause command |
| `party-seek` | Client ➔ Server | `{ roomId, timestamp }` | Broadcast scrub/seek position |
| `send-message` | Client ➔ Server | `{ roomId, text, sender }` | Real-time chat message broadcast |

---

## Quickstart & Local Setup

### Prerequisites
* **Node.js** >= 18.0.0
* **MongoDB** instance (Local or MongoDB Atlas connection string)
* **Expo CLI** (`npx expo`)

### 1. Backend Server Setup
```bash
cd Server
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your MONGO_URI, JWT_SECRET, CLOUDINARY_URL, and OPENSUBTITLES_KEY

# Start in development mode with live reload
npm run dev
```

### 2. Mobile Client Setup
```bash
cd ../App
npm install

# Start the Expo development server
npx expo start

# Run directly on an emulator or physical device
npm run android   # Android Emulator / Device
npm run ios       # iOS Simulator
npm run web       # Web Browser preview
```

---

## Future Roadmap

- [x] High-performance mobile client (iOS / Android) with Expo Router and FlashList
- [x] Stealth stream resolution engine with multi-provider fallbacks
- [x] Real-time Watch Parties with sub-second WebSocket playback sync
- [ ] **Android TV & Apple TV expansion** (Dedicated 10-foot UI using `react-native-tvos` and QR-code bridge login, detailed in [`tv_app_blueprint.md`](tv_app_blueprint.md))
- [ ] Peer-to-Peer WebRTC fallback for direct local stream mesh

---

## Author & Engineering Credits

Architected and developed by **Abdelhadi Hammaz** ([@Lpiks](https://github.com/Lpiks))  
*Senior Full-Stack & Systems Engineer • Co-founder, Stepping Stones Agency*

Distributed under the **ISC License**.
