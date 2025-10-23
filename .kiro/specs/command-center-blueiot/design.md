# Design Document

## Overview

The Command Center with BlueIOT system is a distributed, real-time indoor tracking platform that combines computer vision and UWB positioning technologies. The architecture follows a microservices pattern with clear separation between edge processing (CV and RTLS ingestion), platform services (API, auth, messaging), data fusion, and presentation layers.

The system processes video streams from RTSP cameras through a YOLOv8-based detection pipeline, ingests BlueIOT UWB position data via MQTT, correlates both data sources in a fusion engine, and presents unified tracking information through a WebSocket-powered 3D digital twin interface built with React and Three.js.

## Architecture

### System Layers

The architecture is organized into five primary layers:

**1. Edge Layer**
- RTSP cameras providing video streams
- BlueIOT UWB anchors and tags for positioning
- Edge processing for CV inference (optional GPU acceleration)

**2. Platform Services Layer**
- API Gateway (REST + WebSocket)
- Authentication/Authorization service (JWT-based)
- Event bus (Kafka or RabbitMQ)
- Configuration database (PostgreSQL)

**3. Real-time Processing Layer**
- Computer Vision Pipeline (YOLOv8 + tracking)
- BlueIOT RTLS Ingest service (MQTT consumer)
- Fusion Engine (spatial-temporal correlation)

**4. Data Layer**
- Redis (entity cache, session store)
- TimescaleDB (time-series position data)
- Object Storage (video snapshots, S3-compatible)
- Log aggregation (structured logs)

**5. Presentation Layer**
- Digital Twin UI (React + Three.js)
- Analytics Dashboard
- Alert Management Interface

### Technology Stack

**Backend Services:**
- Runtime: Node.js (TypeScript) for API services, Python for CV pipeline
- API Framework: Express.js with WebSocket support (ws library)
- Message Queue: Kafka for high-throughput event streaming
- Cache: Redis 7.x with pub/sub for real-time updates

**Computer Vision:**
- Detection: YOLOv8 (Ultralytics) for person detection
- Tracking: DeepSORT or ByteTrack for multi-object tracking
- Gender Classification: Lightweight CNN model (MobileNetV3)
- Distance Estimation: Monocular depth estimation with camera calibration

**Frontend:**
- Framework: React 18 with TypeScript
- 3D Rendering: Three.js with React Three Fiber
- State Management: Zustand for global state
- Real-time Communication: WebSocket with automatic reconnection
- UI Components: Tailwind CSS + shadcn/ui

**Data Storage:**
- PostgreSQL 15 for configuration and user data
- TimescaleDB (PostgreSQL extension) for time-series tracking data
- Redis for caching and pub/sub
- MinIO or S3 for object storage

**Infrastructure:**
- Containerization: Docker with Docker Compose for development
- Orchestration: Kubernetes for production (optional)
- Monitoring: Prometheus + Grafana
- Logging: Structured JSON logs with Loki or ELK

## Components and Interfaces

### 1. API Gateway

**Responsibilities:**
- Route HTTP requests to appropriate services
- Manage WebSocket connections for real-time updates
- Enforce authentication and rate limiting
- Aggregate responses from multiple services

**REST Endpoints:**
```
GET    /api/v1/floors                    - List all floors
GET    /api/v1/floors/:id                - Get floor details
GET    /api/v1/floors/:id/occupancy      - Get current occupancy
GET    /api/v1/rooms/:id                 - Get room details
GET    /api/v1/rooms/:id/occupancy       - Get room occupancy
POST   /api/v1/zones                     - Create zone
PUT    /api/v1/zones/:id                 - Update zone config
GET    /api/v1/alerts                    - List alerts
POST   /api/v1/alerts/rules              - Create alert rule
GET    /api/v1/analytics/heatmap         - Get density heatmap
GET    /api/v1/analytics/occupancy       - Get occupancy trends
GET    /api/v1/playback                  - Query historical data
GET    /api/v1/cameras                   - List cameras
POST   /api/v1/cameras                   - Register camera
PUT    /api/v1/cameras/:id/calibration   - Update calibration
GET    /api/v1/tags                      - List BlueIOT tags
POST   /api/v1/tags                      - Register tag
```

**WebSocket Channels:**
```
/ws/live/fusion          - Real-time entity updates
/ws/alerts/stream        - Alert notifications
/ws/occupancy/:room_id   - Room-specific occupancy updates
```

**Interface:**
```typescript
interface APIGateway {
  authenticate(token: string): Promise<User>;
  authorizeRequest(user: User, resource: string, action: string): boolean;
  routeRequest(req: Request): Promise<Response>;
  broadcastToChannel(channel: string, message: any): void;
}
```

### 2. Computer Vision Pipeline

**Responsibilities:**
- Ingest RTSP video streams
- Detect persons in frames
- Track individuals across frames
- Classify gender and estimate distance
- Emit detection events

**Processing Flow:**
1. RTSP stream ingestion (OpenCV or GStreamer)
2. Frame decoding and preprocessing
3. Person detection (YOLOv8)
4. Multi-object tracking (DeepSORT)
5. Gender classification (parallel inference)
6. Distance estimation (camera calibration + bbox analysis)
7. Package detections as JSON events

**Interface:**
```typescript
interface CVPipeline {
  addCamera(config: CameraConfig): void;
  removeCamera(cameraId: string): void;
  getDetections(cameraId: string): Detection[];
  calibrateCamera(cameraId: string, params: CalibrationParams): void;
}

interface Detection {
  detection_id: string;
  camera_id: string;
  timestamp: number;
  bbox: { x: number; y: number; width: number; height: number };
  confidence: number;
  track_id: string;
  gender: 'male' | 'female' | 'unknown';
  gender_confidence: number;
  distance_meters: number;
  estimated_position: { x: number; y: number } | null;
}

interface CameraConfig {
  camera_id: string;
  rtsp_url: string;
  location: { floor_id: string; room_id: string };
  calibration: CalibrationParams;
}

interface CalibrationParams {
  intrinsics: {
    fx: number; fy: number;
    cx: number; cy: number;
  };
  extrinsics: {
    position: { x: number; y: number; z: number };
    rotation: { roll: number; pitch: number; yaw: number };
  };
  height_meters: number;
}
```

### 3. BlueIOT RTLS Ingest Service

**Responsibilities:**
- Connect to BlueIOT RTLS via MQTT
- Normalize position data format
- Validate and filter position updates
- Emit position events to fusion engine

**MQTT Topics:**
```
blueiot/positions/+        - Individual tag positions
blueiot/anchors/status     - Anchor health status
blueiot/system/events      - System events
```

**Interface:**
```typescript
interface RTLSIngest {
  connect(config: MQTTConfig): Promise<void>;
  subscribe(topics: string[]): void;
  getTagPosition(tagId: string): Position | null;
  getActiveTagCount(): number;
}

interface Position {
  tag_id: string;
  timestamp: number;
  coordinates: { x: number; y: number; z: number };
  accuracy: number;
  floor_id: string;
  anchor_count: number;
}

interface MQTTConfig {
  broker_url: string;
  username: string;
  password: string;
  client_id: string;
}
```

### 4. Fusion Engine

**Responsibilities:**
- Receive detections from CV pipeline
- Receive positions from RTLS ingest
- Perform spatial-temporal matching
- Maintain entity identity across sources
- Emit fused entity updates
- Cache current entity states

**Matching Algorithm:**
1. For each new detection, find all UWB positions within spatial threshold (1m) and temporal threshold (300ms)
2. Calculate match score based on distance and time delta
3. If match score exceeds threshold, associate detection with tag
4. If no match, create CV-only entity with estimated coordinates
5. Update entity identity map and emit fused entity

**Interface:**
```typescript
interface FusionEngine {
  processDetection(detection: Detection): void;
  processPosition(position: Position): void;
  getEntity(entityId: string): FusedEntity | null;
  getEntitiesByRoom(roomId: string): FusedEntity[];
  getEntitiesByFloor(floorId: string): FusedEntity[];
}

interface FusedEntity {
  entity_id: string;
  timestamp: number;
  source: 'cv_only' | 'uwb_only' | 'fused';
  position: { x: number; y: number; z: number };
  floor_id: string;
  room_id: string;
  track_id?: string;
  tag_id?: string;
  gender?: 'male' | 'female' | 'unknown';
  confidence: number;
  trajectory: Array<{ x: number; y: number; z: number; timestamp: number }>;
  last_seen: number;
}
```

### 5. Digital Twin Service

**Responsibilities:**
- Serve 3D floor plan models
- Stream entity updates to frontend
- Manage WebSocket subscriptions
- Provide trajectory data

**Interface:**
```typescript
interface DigitalTwinService {
  getFloorModel(floorId: string): FloorModel;
  subscribeToEntities(floorId: string, callback: (entities: FusedEntity[]) => void): void;
  getTrajectory(entityId: string, duration: number): Trajectory;
}

interface FloorModel {
  floor_id: string;
  name: string;
  level: number;
  model_url: string; // glTF or IFC format
  rooms: Room[];
  cameras: CameraLocation[];
  anchors: AnchorLocation[];
}

interface Room {
  room_id: string;
  name: string;
  boundary: Array<{ x: number; y: number }>;
  capacity: number;
  zone_type: 'public' | 'restricted' | 'private';
}
```

### 6. Alert Rules Engine

**Responsibilities:**
- Evaluate alert rules against entity data
- Generate alert events
- Manage alert lifecycle (active, acknowledged, resolved)
- Deliver alerts via event bus

**Rule Types:**
- Occupancy threshold (room count > limit)
- Restricted zone entry (entity in zone during prohibited time)
- Dwell time exceeded (entity in area > duration)
- Crowd density (entities per square meter > threshold)

**Interface:**
```typescript
interface AlertRulesEngine {
  addRule(rule: AlertRule): void;
  removeRule(ruleId: string): void;
  evaluateRules(entities: FusedEntity[]): Alert[];
  acknowledgeAlert(alertId: string, userId: string): void;
}

interface AlertRule {
  rule_id: string;
  name: string;
  type: 'occupancy' | 'zone_entry' | 'dwell_time' | 'density';
  conditions: Record<string, any>;
  actions: AlertAction[];
  enabled: boolean;
}

interface Alert {
  alert_id: string;
  rule_id: string;
  timestamp: number;
  severity: 'info' | 'warning' | 'critical';
  message: string;
  context: {
    room_id?: string;
    floor_id?: string;
    entity_ids?: string[];
    count?: number;
  };
  status: 'active' | 'acknowledged' | 'resolved';
}

interface AlertAction {
  type: 'notify' | 'log' | 'webhook';
  config: Record<string, any>;
}
```

### 7. Analytics Service

**Responsibilities:**
- Query historical data from TimescaleDB
- Generate occupancy reports
- Calculate density heatmaps
- Provide demographic analytics
- Export data to CSV

**Interface:**
```typescript
interface AnalyticsService {
  getOccupancyTrend(params: OccupancyQuery): OccupancyTrend;
  getHeatmap(params: HeatmapQuery): Heatmap;
  getDemographics(params: DemographicsQuery): Demographics;
  exportData(params: ExportQuery): Promise<string>; // Returns CSV URL
}

interface OccupancyQuery {
  room_id?: string;
  floor_id?: string;
  start_time: number;
  end_time: number;
  interval: '1min' | '5min' | '15min' | '1hour';
}

interface OccupancyTrend {
  data_points: Array<{
    timestamp: number;
    count: number;
    male_count: number;
    female_count: number;
  }>;
  average: number;
  peak: number;
  peak_time: number;
}

interface HeatmapQuery {
  floor_id: string;
  start_time: number;
  end_time: number;
  resolution: number; // Grid cell size in meters
}

interface Heatmap {
  floor_id: string;
  grid: number[][]; // 2D array of visit counts
  cell_size: number;
  max_value: number;
}
```

## Data Models

### PostgreSQL Schema

```sql
-- Users and Authentication
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  description TEXT
);

CREATE TABLE user_roles (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, role_id)
);

CREATE TABLE permissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  resource VARCHAR(100) NOT NULL,
  action VARCHAR(50) NOT NULL,
  UNIQUE(resource, action)
);

CREATE TABLE role_permissions (
  role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
  permission_id UUID REFERENCES permissions(id) ON DELETE CASCADE,
  PRIMARY KEY (role_id, permission_id)
);

-- Facility Configuration
CREATE TABLE floors (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  level INTEGER NOT NULL,
  model_url TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE rooms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  floor_id UUID REFERENCES floors(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  boundary JSONB NOT NULL, -- Array of {x, y} points
  capacity INTEGER,
  zone_type VARCHAR(50) DEFAULT 'public',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE cameras (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  rtsp_url TEXT NOT NULL,
  floor_id UUID REFERENCES floors(id),
  room_id UUID REFERENCES rooms(id),
  calibration JSONB, -- Intrinsics and extrinsics
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE uwb_anchors (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  floor_id UUID REFERENCES floors(id),
  position JSONB NOT NULL, -- {x, y, z}
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE uwb_tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tag_id VARCHAR(100) UNIQUE NOT NULL,
  label VARCHAR(255),
  assigned_to VARCHAR(255),
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW()
);

-- Alert Configuration
CREATE TABLE alert_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  type VARCHAR(50) NOT NULL,
  conditions JSONB NOT NULL,
  actions JSONB NOT NULL,
  enabled BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE alerts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  rule_id UUID REFERENCES alert_rules(id),
  timestamp TIMESTAMP NOT NULL,
  severity VARCHAR(50) NOT NULL,
  message TEXT NOT NULL,
  context JSONB,
  status VARCHAR(50) DEFAULT 'active',
  acknowledged_by UUID REFERENCES users(id),
  acknowledged_at TIMESTAMP,
  resolved_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_alerts_timestamp ON alerts(timestamp DESC);
CREATE INDEX idx_alerts_status ON alerts(status);
```

### TimescaleDB Schema

```sql
-- Time-series tracking data
CREATE TABLE entity_positions (
  time TIMESTAMPTZ NOT NULL,
  entity_id UUID NOT NULL,
  source VARCHAR(20) NOT NULL, -- 'cv_only', 'uwb_only', 'fused'
  x DOUBLE PRECISION NOT NULL,
  y DOUBLE PRECISION NOT NULL,
  z DOUBLE PRECISION NOT NULL,
  floor_id UUID NOT NULL,
  room_id UUID,
  track_id VARCHAR(100),
  tag_id VARCHAR(100),
  gender VARCHAR(20),
  confidence DOUBLE PRECISION
);

SELECT create_hypertable('entity_positions', 'time');

CREATE INDEX idx_entity_positions_entity_time ON entity_positions(entity_id, time DESC);
CREATE INDEX idx_entity_positions_room_time ON entity_positions(room_id, time DESC);
CREATE INDEX idx_entity_positions_floor_time ON entity_positions(floor_id, time DESC);

-- Aggregated occupancy metrics
CREATE MATERIALIZED VIEW occupancy_1min
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 minute', time) AS bucket,
  floor_id,
  room_id,
  COUNT(DISTINCT entity_id) AS count,
  COUNT(DISTINCT entity_id) FILTER (WHERE gender = 'male') AS male_count,
  COUNT(DISTINCT entity_id) FILTER (WHERE gender = 'female') AS female_count
FROM entity_positions
GROUP BY bucket, floor_id, room_id;

-- Camera detections (raw CV output)
CREATE TABLE cv_detections (
  time TIMESTAMPTZ NOT NULL,
  detection_id UUID NOT NULL,
  camera_id UUID NOT NULL,
  track_id VARCHAR(100),
  bbox JSONB NOT NULL,
  confidence DOUBLE PRECISION,
  gender VARCHAR(20),
  distance_meters DOUBLE PRECISION
);

SELECT create_hypertable('cv_detections', 'time');

-- UWB positions (raw RTLS output)
CREATE TABLE uwb_positions (
  time TIMESTAMPTZ NOT NULL,
  tag_id VARCHAR(100) NOT NULL,
  x DOUBLE PRECISION NOT NULL,
  y DOUBLE PRECISION NOT NULL,
  z DOUBLE PRECISION NOT NULL,
  accuracy DOUBLE PRECISION,
  anchor_count INTEGER
);

SELECT create_hypertable('uwb_positions', 'time');
```

### Redis Data Structures

```
# Entity cache (hash)
entity:{entity_id} -> {
  entity_id, timestamp, source, position, floor_id, room_id,
  track_id, tag_id, gender, confidence, last_seen
}
TTL: 60 seconds

# Room occupancy (sorted set)
room:{room_id}:entities -> {entity_id: timestamp}
TTL: 60 seconds

# Floor occupancy (sorted set)
floor:{floor_id}:entities -> {entity_id: timestamp}
TTL: 60 seconds

# Tag-to-entity mapping (string)
tag:{tag_id}:entity -> entity_id
TTL: 60 seconds

# Track-to-entity mapping (string)
track:{track_id}:entity -> entity_id
TTL: 60 seconds

# Pub/Sub channels
channel:fusion:updates -> FusedEntity messages
channel:alerts -> Alert messages
channel:occupancy:{room_id} -> Occupancy updates
```

## Error Handling

### CV Pipeline Errors

**Camera Connection Failure:**
- Retry connection with exponential backoff (1s, 2s, 4s, 8s, max 30s)
- After 5 failed attempts, mark camera as offline
- Emit camera status event to monitoring
- Continue processing other cameras

**Detection Inference Failure:**
- Log error with frame metadata
- Skip frame and continue with next
- If consecutive failures exceed 10, restart inference engine
- Emit metric for failed inference rate

**Tracking Loss:**
- Maintain track for 3 seconds without detection
- After 3 seconds, mark track as lost
- Emit track termination event to fusion engine

### RTLS Ingest Errors

**MQTT Connection Loss:**
- Attempt reconnection immediately
- Use exponential backoff for subsequent attempts
- Buffer position updates during disconnection (max 1000 messages)
- Replay buffered messages on reconnection

**Invalid Position Data:**
- Validate position coordinates against floor boundaries
- Discard positions with accuracy > 1 meter
- Log validation errors for debugging
- Emit metric for invalid position rate

### Fusion Engine Errors

**Matching Timeout:**
- If no match found within 500ms, create unmatched entity
- Continue processing subsequent detections/positions
- Emit metric for unmatched rate

**Entity State Inconsistency:**
- If entity appears in multiple rooms simultaneously, use most recent position
- Log inconsistency for investigation
- Emit metric for state conflicts

### API Gateway Errors

**WebSocket Disconnection:**
- Client implements automatic reconnection with exponential backoff
- Server maintains subscription state for 30 seconds
- On reconnection, send full state snapshot

**Rate Limit Exceeded:**
- Return 429 status with Retry-After header
- Log rate limit violations per user
- Implement token bucket algorithm (100 requests per minute per user)

**Authentication Failure:**
- Return 401 status with error details
- Log failed authentication attempts
- Implement account lockout after 5 failed attempts in 15 minutes

### Data Storage Errors

**TimescaleDB Write Failure:**
- Buffer writes in memory (max 10,000 records)
- Retry write with exponential backoff
- If buffer full, drop oldest records and emit alert
- Continue real-time processing (don't block on storage)

**Redis Connection Loss:**
- Fusion engine continues processing without cache
- Entity state maintained in memory
- On reconnection, repopulate cache from memory state
- Emit degraded mode alert

## Testing Strategy

### Unit Testing

**Coverage Target:** 80% code coverage for all services

**CV Pipeline:**
- Test detection parsing and validation
- Test distance estimation calculations
- Test camera calibration transformations
- Mock RTSP streams with test videos

**Fusion Engine:**
- Test spatial-temporal matching algorithm
- Test entity identity maintenance
- Test trajectory building
- Mock detection and position inputs

**API Gateway:**
- Test authentication and authorization logic
- Test request routing and validation
- Test WebSocket message handling
- Mock downstream services

**Tools:** Jest for Node.js services, pytest for Python CV pipeline

### Integration Testing

**CV + Fusion:**
- Test end-to-end detection to entity flow
- Verify entity creation and updates
- Test multi-camera tracking consistency

**RTLS + Fusion:**
- Test position ingestion and entity association
- Verify tag-to-entity mapping
- Test position accuracy validation

**API + Services:**
- Test REST endpoint responses
- Test WebSocket subscription and updates
- Verify data consistency across services

**Tools:** Docker Compose test environment, Postman/Newman for API tests

### End-to-End Testing

**Scenarios:**
1. Person enters room (CV detection only)
2. Tagged person moves through multiple rooms
3. Multiple people in same room (CV + UWB)
4. Alert triggered by occupancy threshold
5. Historical playback of movement
6. Camera failure and recovery

**Tools:** Playwright for UI testing, custom test harness for data injection

### Performance Testing

**Load Tests:**
- 100 concurrent cameras at 15 FPS
- 1000 concurrent UWB tags at 10 Hz
- 100 concurrent WebSocket clients
- 1000 API requests per second

**Metrics:**
- Detection processing latency < 200ms (p95)
- Fusion processing latency < 100ms (p95)
- WebSocket message delivery < 50ms (p95)
- API response time < 500ms (p95)

**Tools:** k6 for load testing, Prometheus for metrics collection

### Security Testing

**Authentication:**
- Test JWT validation and expiration
- Test role-based access control
- Test session management

**Input Validation:**
- Test SQL injection prevention
- Test XSS prevention in UI
- Test API parameter validation

**Privacy:**
- Verify no PII in logs
- Test face anonymization
- Verify data retention policies

**Tools:** OWASP ZAP for vulnerability scanning, manual security review
