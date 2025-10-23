# Command Center with BlueIOT — Full Mermaid Diagram Set

> All diagrams reflect the **updated scope**: **Computer Vision + BlueIOT RTLS only**. No LiDAR hardware. Use these as a shared artifact for engineering and the executive board.

---

## 1) High-Level System Architecture (C4-Style)
```mermaid
flowchart LR
    subgraph Clients[Operators & Integrations]
        OP[Operator Dashboard (Web)]
        APIClient[External API Clients]
    end

    subgraph Edge[Edge / On-Prem]
        CAM1[RTSP Cameras]
        CAMN[More Cameras]
        UWB[BlueIOT UWB Anchors]
        TAGS[BlueIOT Tags]
    end

    subgraph Platform[Platform Services]
        direction TB
        GW[API Gateway (REST/WS)]
        AUTH[AuthN/Z (JWT, RBAC)]
        WS[WebSocket Hub]
        MQ[(Event Bus: Kafka/RabbitMQ)]
        CFG[(Config DB: PostgreSQL)]
    end

    subgraph Realtime[Realtime & Fusion]
        CV[Computer Vision Pipeline (YOLOv8/DeepStream)]
        RTLS[BlueIOT RTLS Ingest (MQTT/HTTP)]
        FUSION[Fusion Engine (CV + UWB)]
    end

    subgraph Data[Data Services]
        REDIS[(Redis - cache)]
        TS[(TimescaleDB - time series)]
        S3[(Object Storage - snapshots/clips)]
        LOG[(Log store)]
    end

    subgraph UI[Digital Twin & Analytics]
        DTWIN[Digital Twin Service (Three.js)]
        ANALYTICS[Analytics API]
        ALERTS[Alert Rules Engine]
    end

    %% Edges
    OP <--> GW
    APIClient <--> GW
    GW <--> AUTH
    GW <--> WS

    CAM1 --> CV
    CAMN --> CV

    UWB -. UWB RF .-> RTLS
    TAGS -. emits position .-> UWB

    RTLS --> FUSION
    CV --> FUSION

    FUSION <--> REDIS
    FUSION --> TS
    CV --> S3

    GW <--> DTWIN
    GW <--> ANALYTICS
    GW <--> ALERTS

    ALERTS --> MQ
    MQ --> GW

    DTWIN --> OP
    ANALYTICS --> OP
    ALERTS --> OP

    GW <--> CFG
    GW --> LOG
```

---

## 2) Data Flow Diagram (Level-1)
```mermaid
flowchart TB
    CAM[(Cameras)] -->|RTSP| CV[CV Detector]
    CV -->|Detections JSON| FUSION[Fusion Engine]

    TAGS[(BlueIOT Tags)] --> UWB[(UWB Anchors)] -->|UWB packets| RTLS[RTLS Engine]
    RTLS -->|positions JSON| FUSION

    FUSION -->|Fused entities| WS[WebSocket Hub]
    FUSION -->|Write| TS[(TimescaleDB)]
    FUSION -->|Cache| REDIS[(Redis)]

    WS --> DTWIN[Digital Twin Frontend]
    DTWIN --> OP[Operator]

    FUSION --> ALERTS[Alert Rules]
    ALERTS -->|Events| MQ[(Kafka/RabbitMQ)]
    MQ --> GW[API Gateway]
    GW --> OP
```

---

## 3) Live Tracking Sequence (Realtime Update)
```mermaid
sequenceDiagram
    participant CAM as Camera (RTSP)
    participant CV as CV Pipeline
    participant RTLS as BlueIOT RTLS
    participant F as Fusion Engine
    participant R as Redis Cache
    participant WS as WebSocket Hub
    participant UI as Digital Twin UI

    CAM->>CV: Video frames
    CV-->>F: {camera_id, detections[], ts}

    RTLS-->>F: {tag_id, x,y,z, ts}

    F->>F: Nearest-neighbor match (tag↔detection)
    F->>R: Cache fused entities
    F->>WS: Publish delta updates (room, floor, coords)
    WS-->>UI: Push to subscribed clients
```

---

## 4) Alert Workflow (Overcrowding Example)
```mermaid
sequenceDiagram
    participant F as Fusion Engine
    participant A as Alert Rules Engine
    participant MQ as Event Bus
    participant GW as API Gateway
    participant UI as Dashboard

    F->>A: room_metrics(room=302, count=17)
    A->>A: Evaluate rule: count > threshold(15)
    A-->>MQ: Emit event(overcrowding, room=302)
    MQ-->>GW: Deliver event
    GW-->>UI: Notify via WS (banner + sound)
    UI-->>UI: Show heatmap, highlight room 302
```

---

## 5) Computer Vision Pipeline (Detail)
```mermaid
flowchart LR
    IN[RTSP Ingest] --> DECODE[Decode Frames]
    DECODE --> DET[Person Detection (YOLOv8)]
    DET --> TRACK[Multi-Object Tracking]
    TRACK --> GENDER[Gender Classification]
    TRACK --> DIST[Distance Estimation]
    DIST --> CALIB[Camera Calibration (intrinsics/extrinsics)]
    GENDER --> PKG[Package Detections]
    CALIB --> PKG
    PKG --> OUT[Detections JSON → Fusion]
```

---

## 6) BlueIOT RTLS Ingestion
```mermaid
flowchart TB
    TAGS[UWB Tags] --> UWB[Anchors]
    UWB --> RTLS[BlueIOT RTLS Server]
    RTLS -->|MQTT topics| BRIDGE[Ingest Service]
    BRIDGE -->|Normalize JSON| FUSION[Fusion Engine]
    BRIDGE -->|Mirror| REDIS[(Redis)]
    BRIDGE -->|Persist| TS[(TimescaleDB)]
```

---

## 7) Fusion Algorithm — Matching & Identity Maintenance
```mermaid
flowchart TB
    subgraph Inputs
        D[Detections: {bbox, cam, ts}]
        P[Positions: {tag_id, x,y,z, ts}]
    end

    D --> MATCH[Spatial-Temporal Matching]
    P --> MATCH

    MATCH -->|< 1m & Δt < 300ms| ASSOC[Associate tag↔person]
    MATCH -->|no match| UNTAG[Untethered person (CV-only)]

    ASSOC --> IDMAP[Update Identity Map]
    UNTAG --> EST[Estimate XY via camera geometry]

    IDMAP --> FUSED[Fused Entity Stream]
    EST --> FUSED

    FUSED --> CACHE[Redis]
    FUSED --> STORE[TimescaleDB]
```

---

## 8) Digital Twin Rendering Flow
```mermaid
flowchart LR
    WS[WS Subscriptions] --> STOREY[Floor/Room Loader]
    STOREY --> MODEL[Load glTF/IFC]
    WS --> ENTITIES[Avatar/Marker Manager]
    ENTITIES --> PATHS[Trajectory Builder]
    MODEL --> RENDER[Three.js Renderer]
    PATHS --> RENDER
    RENDER --> UI[Operator UI]
```

---

## 9) RBAC & Auth Flow
```mermaid
flowchart TB
    LOGIN[Login Request] --> AUTH[Auth Service]
    AUTH -->|Verify creds| JWT[Issue JWT]
    JWT --> GATE[API Gateway]
    GATE -->|Check roles/claims| ALLOW{Authorized?}
    ALLOW -->|yes| ACCESS[Access resource]
    ALLOW -->|no| DENY[403]
```

---

## 10) Entity-Relationship Diagram (Storage)
```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ ROLES : assigned
    ROLES ||--o{ PERMISSIONS : grants

    FLOORS ||--o{ ROOMS : contains
    ROOMS ||--o{ CAMERAS : contains
    ROOMS ||--o{ ZONES : defines

    TAGS ||--o{ POSITIONS : emits
    CAMERAS ||--o{ DETECTIONS : produces

    PERSONS ||--o{ TRACKS : has
    TAGS ||--o{ PERSONS : may_link

    EVENTS ||--o{ ALERTS : triggers

    USERS {
      uuid id
      string email
      string name
    }
    TAGS {
      uuid id
      string label
      string hash_id
    }
    POSITIONS {
      time ts
      float x
      float y
      float z
      uuid tag_id
    }
    DETECTIONS {
      time ts
      string camera_id
      json bbox
      string gender
      string activity
      float distance_m
    }
    TRACKS {
      uuid id
      time ts
      uuid person_id
      float x
      float y
      float z
      string source  
    }
```

---

## 11) Use Case Diagram (Actors & Goals)
```mermaid
flowchart TB
    actor1([Operator])
    actor2([Admin])
    actor3([Security Manager])

    subgraph UseCases
        UC1((Monitor Occupancy))
        UC2((View Digital Twin))
        UC3((Configure Zones))
        UC4((Set Alert Rules))
        UC5((Investigate Event))
        UC6((Playback History))
        UC7((Manage Devices))
        UC8((Export Analytics))
    end

    actor1 --> UC1
    actor1 --> UC2
    actor1 --> UC5
    actor1 --> UC6
    actor3 --> UC4
    actor3 --> UC5
    actor2 --> UC3
    actor2 --> UC7
    actor3 --> UC8
```

---

## 12) Room-Level Distance Estimation Logic (CV-Only Areas)
```mermaid
flowchart LR
    DET[Detections + bbox] --> DEPTH[Monocular Depth Estimation (optional)]
    DEPTH --> SCALE[Scale via known refs (room size, camera height)]
    SCALE --> PROJ[Project to room plane]
    PROJ --> XY[Approx XY coordinates]
    XY --> OUT[Emit as CV-only person]
```

---

## 13) Health & Telemetry (SRE View)
```mermaid
flowchart TB
    NODE[Services] --> METRICS[Prometheus Exporters]
    METRICS --> PROM[Prometheus]
    PROM --> GRAF[Grafana Dashboards]
    NODE --> LOGS[Structured Logs]
    LOGS --> LOKI[Loki/ELK]
    LOKI --> GRAF
```

---

## 14) Batch Analytics Pipeline
```mermaid
gantt
    title Nightly Analytics Jobs
    dateFormat  YYYY-MM-DD
    section ETL
    Extract Raw Positions :done, etl1, 2025-10-20, 1d
    Aggregate Occupancy   :active, etl2, 2025-10-21, 2d
    Heatmap Generation    : etl3, 2025-10-23, 2d
    Export Reports (CSV)  : etl4, 2025-10-25, 1d
```

---

## 15) Failure & Retry State Machine (Fusion)
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Ingesting: receive detections/positions
    Ingesting --> Matching
    Matching --> Publishing: success
    Publishing --> Idle

    Matching --> Backoff: no-position or no-detection
    Backoff --> Matching: retry window
    Backoff --> Degraded: timeout

    Degraded --> Recovering: RTLS or CV restored
    Recovering --> Matching
```

---

## 16) PTZ Automation (Optional Feature Toggle)
```mermaid
sequenceDiagram
    participant A as Alert Rules
    participant PTZ as PTZ Controller
    participant CAM as Camera
    participant UI as Dashboard

    A-->>PTZ: focus(zone=302, target_id=P01)
    PTZ->>CAM: moveTo(preset) + zoomTo(ROI)
    CAM-->>UI: live view centered on target
```

---

## 17) API Surface (Summary)
```mermaid
flowchart TB
    subgraph REST
      GET1[GET /floors/:id/occupancy]
      GET2[GET /alerts]
      POST1[POST /zones/:id/config]
      GET3[GET /analytics/heatmap?room=]
    end
    subgraph WS
      CH1([/live/fusion])
      CH2([/alerts/stream])
    end

    GET1 --> Consumers
    GET2 --> Consumers
    POST1 --> Admin
    GET3 --> Consumers
    CH1 --> Dashboard
    CH2 --> Dashboard
```

---

### Notes
- All diagrams are **editable** Mermaid blocks.
- If you need variants per site (e.g., hospital vs. office), we can fork these and parameterize rooms/floors.

