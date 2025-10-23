# Implementation Plan

## Phase 1: Demo Dashboard (Executive Board Preview)

> **Dashboard Access Milestones:**
> - **After Task 4**: Basic 3D view with moving entities (minimal viable demo)
> - **After Task 6**: Full-featured dashboard with alerts (recommended for executive review)
> - **After Task 10**: Production-ready standalone demo package
> 
> **How to Access:**
> 1. Navigate to the frontend directory: `cd frontend` (or your project structure)
> 2. Install dependencies: `npm install`
> 3. Start development server: `npm run dev`
> 4. Open browser to: `http://localhost:5173` (or the URL shown in terminal)
> 5. The dashboard will load with dummy data automatically - no backend required!

- [x] 1. Set up frontend project structure





  - Initialize React app with Vite for fast development
  - Configure TypeScript with strict mode
  - Set up Tailwind CSS for styling
  - Install Three.js and React Three Fiber for 3D rendering
  - Install Zustand for state management
  - Configure ESLint and Prettier for code formatting
  - _Requirements: 1.1, 1.2, 1.3_

- [x] 2. Create dummy data generator for demo





  - Create TypeScript interfaces for FusedEntity, Room, Floor, Alert
  - Generate sample floor plan data (2-3 floors with 5-10 rooms each)
  - Create dummy entity generator with realistic movement patterns
  - Generate sample alert data with various severity levels
  - Create occupancy and demographic mock data
  - Implement data update simulator to mimic real-time updates (10 Hz)
  - _Requirements: 1.1, 1.2, 6.1, 6.2_

- [x] 3. Build 3D floor plan renderer with dummy data



  - Create Three.js scene with camera, lights, and controls
  - Generate floor model from room boundary data (extruded polygons)
  - Render room boundaries with labels
  - Add camera position markers (dummy locations)
  - Add anchor position markers (dummy locations)
  - Implement orbit controls for camera navigation
  - Add floor selector to switch between levels
  - _Requirements: 1.3, 8.1, 8.2, 8.3_

- [x] 4. Implement real-time entity visualization with dummy data





  - Create entity avatar component (cylinder or humanoid mesh)
  - Animate entity positions using dummy data updates
  - Render entity trajectories as line paths (last 30 seconds)
  - Color-code entities by source (CV-only: blue, UWB-only: green, fused: purple)
  - Add entity labels with ID and gender information
  - Implement smooth position interpolation for realistic movement
  - _Requirements: 1.1, 1.2, 1.4, 1.5_
  - **🎯 MILESTONE: First viewable dashboard with animated movement**

- [x] 5. Create occupancy dashboard panel with dummy data





  - Display current occupancy count per room (grid or list view)
  - Display current occupancy count per floor (summary cards)
  - Show gender distribution with pie chart or bar chart
  - Add room selection to highlight room on 3D view
  - Update counts in real-time from dummy data simulator
  - Add occupancy percentage indicators (current/capacity)
  - _Requirements: 6.1, 6.2_

- [x] 6. Build alert notification system with dummy data





  - Display alert banner at top of screen with severity color coding
  - Show alert list panel with active, acknowledged, and resolved alerts
  - Implement alert acknowledgment action (updates dummy data state)
  - Highlight affected room on 3D floor plan when alert is selected
  - Add alert filtering by severity and status
  - Simulate new alerts appearing every 30-60 seconds
  - _Requirements: 5.5_
  - **🎯 MILESTONE: Recommended for Executive Board presentation**

- [x] 7. Create analytics dashboard views with dummy data





  - Build occupancy trend chart using Chart.js or Recharts (last 24 hours)
  - Create density heatmap overlay on floor plan (color-coded grid)
  - Add demographic analytics panel with gender breakdown pie chart
  - Implement time range selector for analytics (1h, 6h, 24h, 7d)
  - Show peak occupancy times and statistics
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [x] 8. Implement historical playback interface with dummy data





  - Create timeline scrubber component with play/pause controls
  - Add date/time range picker for selecting playback period
  - Render entity movements from pre-recorded dummy data
  - Support configurable playback speed (1x, 2x, 4x, 8x, 16x)
  - Add room and floor filters for playback
  - Display timestamp indicator during playback
  - _Requirements: 7.2, 7.3, 7.4_

- [x] 9. Add UI polish and demo-ready features





  - Create responsive layout that works on desktop and large displays
  - Add dark mode theme for command center aesthetic
  - Implement smooth transitions and animations
  - Add loading states and skeleton screens
  - Create demo mode toggle to restart simulation
  - Add keyboard shortcuts for common actions (space: play/pause, arrow keys: navigate)
  - Include company branding and logo placeholders
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 10. Create demo deployment package
  - Build production-optimized frontend bundle
  - Create standalone HTML demo that runs without backend
  - Package demo with sample data embedded
  - Create README with demo instructions and features list
  - Add screenshot/video capture of key features for presentation
  - _Requirements: 1.1, 1.2, 1.3_
  - **🎯 MILESTONE: Shareable demo package (can be sent to executives or deployed to web)**

## Phase 2: Backend Infrastructure

- [ ] 11. Set up backend project structure and development environment

- [ ] 11. Set up backend project structure and development environment
  - Create monorepo structure with separate packages for backend services, CV pipeline, and frontend
  - Configure TypeScript for Node.js services with strict mode
  - Set up Python environment for CV pipeline with virtual environment
  - Create Docker Compose configuration for local development (PostgreSQL, TimescaleDB, Redis, Kafka, MinIO)
  - Configure ESLint and Prettier for code formatting
  - Set up environment variable management with dotenv
  - _Requirements: 10.1, 10.2_

- [ ] 12. Implement database schemas and migrations
  - Create PostgreSQL migration scripts for users, roles, permissions tables
  - Create PostgreSQL migration scripts for floors, rooms, cameras, anchors, tags tables
  - Create PostgreSQL migration scripts for alert_rules and alerts tables
  - Create TimescaleDB hypertable for entity_positions with indexes
  - Create TimescaleDB hypertables for cv_detections and uwb_positions
  - Create continuous aggregate view for occupancy_1min
  - Write database seeding script with sample floors, rooms, and cameras
  - _Requirements: 8.1, 8.2, 8.3, 6.5_

- [ ] 13. Build authentication and authorization service
  - Implement user registration and login endpoints with password hashing (bcrypt)
  - Implement JWT token generation and validation middleware
  - Create RBAC middleware to check user permissions based on roles
  - Implement session management with Redis for token blacklisting
  - Create endpoints for role and permission management
  - _Requirements: 9.5_

- [ ] 14. Develop API Gateway with WebSocket support
  - Create Express.js server with REST route handlers
  - Implement WebSocket server using ws library with connection management
  - Create authentication middleware for both REST and WebSocket
  - Implement rate limiting middleware using token bucket algorithm
  - Create REST endpoints for floors, rooms, cameras, tags (CRUD operations)
  - Create WebSocket channels for /ws/live/fusion, /ws/alerts/stream, /ws/occupancy/:room_id
  - Implement WebSocket subscription management and message broadcasting
  - Add request validation middleware using Joi or Zod
  - _Requirements: 1.1, 5.5, 8.1, 8.2, 8.3_

## Phase 3: Real-time Processing Services

- [ ] 15. Implement Computer Vision pipeline
- [ ] 15.1 Create RTSP stream ingestion module
  - Implement RTSP stream reader using OpenCV VideoCapture
  - Create frame buffer with configurable size for processing queue
  - Implement frame rate control to maintain 15 FPS processing
  - Add camera connection retry logic with exponential backoff
  - Emit camera status events (connected, disconnected, error)
  - _Requirements: 2.5, 8.2_

- [ ] 15.2 Implement person detection using YOLOv8
  - Load YOLOv8 model (yolov8n or yolov8s for speed)
  - Create detection inference function with batch processing support
  - Filter detections to only include person class (class_id=0)
  - Apply confidence threshold (minimum 0.4) to detections
  - Convert YOLO output to Detection interface format
  - _Requirements: 2.1_

- [ ] 15.3 Add multi-object tracking
  - Implement DeepSORT or ByteTrack for tracking across frames
  - Assign unique track_id to each detected person
  - Maintain track state for 3 seconds after last detection
  - Handle track creation, update, and termination
  - _Requirements: 2.4_

- [ ] 15.4 Implement gender classification
  - Load lightweight gender classification model (MobileNetV3-based)
  - Extract person crops from bounding boxes
  - Run gender inference on crops in parallel with detection
  - Add gender and confidence to Detection output
  - _Requirements: 2.3_

- [ ] 15.5 Create distance estimation module
  - Implement camera calibration parameter loading from database
  - Calculate distance using bbox height and camera intrinsics
  - Convert camera coordinates to room coordinates using extrinsics
  - Estimate 2D position (x, y) in room coordinate system
  - Add distance_meters and estimated_position to Detection output
  - _Requirements: 2.2, 8.4_

- [ ] 15.6 Package and emit detection events
  - Create detection event publisher to Kafka topic "cv.detections"
  - Format detections as JSON with all required fields
  - Add error handling for publishing failures with retry logic
  - Implement detection buffering during Kafka unavailability
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 15.7 Write unit tests for CV pipeline components
  - Test detection parsing and bbox validation
  - Test distance calculation with known camera parameters
  - Test coordinate transformation from camera to room space
  - Mock RTSP streams with test video files
  - _Requirements: 2.1, 2.2_

- [ ] 16. Develop BlueIOT RTLS ingest service
- [ ] 16.1 Create MQTT client for BlueIOT connection
  - Implement MQTT connection using mqtt.js library
  - Subscribe to blueiot/positions/+ topic for tag positions
  - Subscribe to blueiot/anchors/status for anchor health
  - Implement connection retry with exponential backoff
  - Add MQTT message buffering during disconnection (max 1000 messages)
  - _Requirements: 3.1, 3.2_

- [ ] 16.2 Implement position data normalization
  - Parse BlueIOT position messages to Position interface
  - Validate position coordinates against floor boundaries
  - Filter positions with accuracy > 1 meter
  - Add floor_id mapping based on z-coordinate or anchor location
  - _Requirements: 3.3, 3.4_

- [ ] 16.3 Publish position events to Kafka
  - Create position event publisher to Kafka topic "rtls.positions"
  - Format positions as JSON with normalized fields
  - Implement tag activity tracking (last_seen timestamp)
  - Mark tags as inactive after 5 seconds without updates
  - _Requirements: 3.2, 3.5_

- [ ] 16.4 Write unit tests for RTLS ingest
  - Test MQTT message parsing and validation
  - Test position coordinate validation
  - Test tag activity state management
  - Mock MQTT broker with test messages
  - _Requirements: 3.1, 3.2, 3.3_

- [ ] 17. Build Fusion Engine for data correlation
- [ ] 17.1 Create Kafka consumers for detections and positions
  - Implement Kafka consumer for "cv.detections" topic
  - Implement Kafka consumer for "rtls.positions" topic
  - Set up consumer groups with proper offset management
  - Add message deserialization and validation
  - _Requirements: 4.1_

- [ ] 17.2 Implement spatial-temporal matching algorithm
  - Create matching function that finds UWB positions within 1m of CV detection
  - Filter matches by temporal threshold (300ms)
  - Calculate match score based on spatial distance and time delta
  - Select best match if multiple candidates exist
  - _Requirements: 4.1_

- [ ] 17.3 Build entity identity management
  - Create entity ID generation (UUID v4)
  - Maintain tag-to-entity and track-to-entity mappings in Redis
  - Handle entity creation for CV-only, UWB-only, and fused sources
  - Update entity state on each new detection or position
  - Implement entity expiration after 60 seconds without updates
  - _Requirements: 4.2, 4.3, 4.4_

- [ ] 17.4 Implement trajectory tracking
  - Store last 30 seconds of positions for each entity
  - Maintain trajectory as array of {x, y, z, timestamp} points
  - Limit trajectory to maximum 300 points (at 10 Hz)
  - Prune old trajectory points beyond 30 second window
  - _Requirements: 1.5_

- [ ] 17.5 Create entity caching in Redis
  - Store fused entities in Redis hash with key "entity:{entity_id}"
  - Set TTL of 60 seconds for entity cache entries
  - Maintain room and floor occupancy sorted sets
  - Update tag and track mapping keys
  - _Requirements: 4.5_

- [ ] 17.6 Publish fused entity updates
  - Publish entity updates to Redis pub/sub channel "fusion:updates"
  - Publish entity updates to Kafka topic "fusion.entities"
  - Include full entity state in each update message
  - Implement delta updates for efficiency (only changed fields)
  - _Requirements: 1.1, 1.2_

- [ ] 17.7 Persist entity positions to TimescaleDB
  - Write entity positions to entity_positions hypertable
  - Batch inserts for efficiency (100 records per batch)
  - Handle write failures with in-memory buffering
  - Implement async writes to avoid blocking real-time processing
  - _Requirements: 6.5, 7.1_

- [ ] 17.8 Write unit tests for Fusion Engine
  - Test spatial-temporal matching with various scenarios
  - Test entity identity maintenance across updates
  - Test trajectory building and pruning
  - Mock Kafka messages and Redis operations
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ] 18. Implement Alert Rules Engine
- [ ] 18.1 Create alert rule configuration management
  - Implement CRUD endpoints for alert rules in API Gateway
  - Store alert rules in PostgreSQL alert_rules table
  - Load active rules into memory on service startup
  - Implement rule hot-reloading on configuration changes
  - _Requirements: 5.1, 5.3_

- [ ] 18.2 Build rule evaluation engine
  - Create occupancy threshold rule evaluator (room count > limit)
  - Create restricted zone entry rule evaluator (entity in zone during prohibited time)
  - Create dwell time rule evaluator (entity in area > duration)
  - Create crowd density rule evaluator (entities per square meter > threshold)
  - Run rule evaluation every 1 second against current entity state
  - _Requirements: 5.2, 5.4_

- [ ] 18.3 Implement alert generation and lifecycle
  - Generate alert with unique ID, timestamp, severity, and context
  - Store alerts in PostgreSQL alerts table
  - Implement alert deduplication (don't create duplicate active alerts)
  - Create alert acknowledgment endpoint
  - Implement auto-resolution when condition no longer met
  - _Requirements: 5.2, 5.5_

- [ ] 18.4 Publish alerts to event bus
  - Publish alerts to Kafka topic "alerts.events"
  - Publish alerts to Redis pub/sub channel "alerts"
  - Include full alert details and context in message
  - _Requirements: 5.5_

- [ ] 18.5 Write unit tests for Alert Rules Engine
  - Test each rule type evaluation logic
  - Test alert deduplication
  - Test alert lifecycle state transitions
  - Mock entity data and time functions
  - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [ ] 19. Develop Analytics Service
- [ ] 19.1 Implement occupancy trend queries
  - Create endpoint GET /api/v1/analytics/occupancy with time range parameters
  - Query occupancy_1min materialized view from TimescaleDB
  - Support filtering by room_id or floor_id
  - Calculate average, peak, and peak_time statistics
  - Return time-series data with configurable intervals
  - _Requirements: 6.1, 6.2, 6.3_

- [ ] 19.2 Create density heatmap generation
  - Create endpoint GET /api/v1/analytics/heatmap with floor and time range
  - Query entity_positions for specified time window
  - Divide floor into grid cells (configurable resolution)
  - Count entity visits per grid cell
  - Return 2D array of visit counts with metadata
  - _Requirements: 6.4_

- [ ] 19.3 Implement demographic analytics
  - Query entity_positions with gender aggregation
  - Calculate gender distribution percentages
  - Support filtering by room, floor, and time range
  - Return demographic breakdown with counts
  - _Requirements: 6.2_

- [ ] 19.4 Build data export functionality
  - Create endpoint GET /api/v1/analytics/export with query parameters
  - Query entity_positions for specified criteria
  - Generate CSV file with position data
  - Upload CSV to MinIO/S3 object storage
  - Return signed URL for download with 1-hour expiration
  - _Requirements: 7.5_

- [ ] 19.5 Write unit tests for Analytics Service
  - Test occupancy trend calculation logic
  - Test heatmap grid generation
  - Test demographic aggregation
  - Mock TimescaleDB queries
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 20. Create Digital Twin frontend application
- [ ] 20.1 Set up React application with TypeScript
  - Initialize React app with Vite for fast development
  - Configure TypeScript with strict mode
  - Set up Tailwind CSS for styling
  - Install Three.js and React Three Fiber for 3D rendering
  - Install Zustand for state management
  - Configure WebSocket client with auto-reconnection
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 20.2 Implement authentication UI
  - Create login page with email and password fields
  - Implement JWT token storage in localStorage
  - Create authentication context and hooks
  - Add protected route wrapper for authenticated pages
  - Implement logout functionality with token cleanup
  - _Requirements: 9.5_

- [ ] 20.3 Build 3D floor plan renderer
  - Create Three.js scene with camera, lights, and controls
  - Load floor model from glTF file (or generate from room boundaries)
  - Render room boundaries as extruded polygons
  - Add camera position markers on floor plan
  - Add anchor position markers on floor plan
  - Implement orbit controls for camera navigation
  - _Requirements: 1.3, 8.1, 8.2, 8.3_

- [ ] 20.4 Implement real-time entity visualization
  - Create entity avatar component (cylinder or humanoid mesh)
  - Subscribe to WebSocket channel /ws/live/fusion
  - Update entity positions in 3D scene on WebSocket messages
  - Render entity trajectories as line paths
  - Color-code entities by source (CV-only, UWB-only, fused)
  - Add entity labels with ID or tag information
  - _Requirements: 1.1, 1.2, 1.4, 1.5_

- [ ] 20.5 Create occupancy dashboard panel
  - Display current occupancy count per room
  - Display current occupancy count per floor
  - Show gender distribution with visual breakdown
  - Update counts in real-time from WebSocket updates
  - Add room selection to filter entity view
  - _Requirements: 6.1, 6.2_

- [ ] 20.6 Build alert notification system
  - Subscribe to WebSocket channel /ws/alerts/stream
  - Display alert banner at top of screen with severity color
  - Play audio notification on critical alerts
  - Show alert list panel with active, acknowledged, and resolved alerts
  - Implement alert acknowledgment action
  - Highlight affected room on 3D floor plan
  - _Requirements: 5.5_

- [ ] 20.7 Implement historical playback interface
  - Create timeline scrubber component with play/pause controls
  - Add date/time range picker for selecting playback period
  - Fetch historical data from GET /api/v1/playback endpoint
  - Render entity movements at configurable playback speed (1x to 16x)
  - Add room and floor filters for playback
  - Display timestamp indicator during playback
  - _Requirements: 7.2, 7.3, 7.4_

- [ ] 20.8 Create analytics dashboard views
  - Build occupancy trend chart using Chart.js or Recharts
  - Create density heatmap overlay on floor plan
  - Add demographic analytics panel with pie charts
  - Implement time range selector for analytics queries
  - Add export button to download CSV data
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 7.5_

- [ ] 20.9 Write component tests for frontend
  - Test authentication flow and protected routes
  - Test WebSocket connection and reconnection
  - Test entity rendering and updates
  - Test alert notification display
  - Use React Testing Library and Vitest
  - _Requirements: 1.1, 1.2, 5.5_

- [ ] 21. Implement configuration management UI
- [ ] 21.1 Create floor and room management interface
  - Build floor list view with add/edit/delete actions
  - Create floor form with name, level, and model upload
  - Build room list view per floor
  - Create room form with name, boundary editor, capacity, and zone type
  - Implement visual boundary editor on floor plan
  - _Requirements: 8.1_

- [ ] 21.2 Build camera configuration interface
  - Create camera list view with status indicators
  - Build camera registration form with RTSP URL and location
  - Implement camera calibration parameter editor
  - Add camera test button to verify RTSP connection
  - Show live preview from camera stream
  - _Requirements: 8.2, 8.4_

- [ ] 21.3 Create BlueIOT tag management interface
  - Build tag list view with status and assignment
  - Create tag registration form with tag_id and label
  - Implement tag assignment to users or objects
  - Show tag last-seen timestamp and position
  - Add tag activation/deactivation toggle
  - _Requirements: 8.3_

- [ ] 21.4 Implement alert rule configuration UI
  - Create alert rule list view with enable/disable toggles
  - Build rule creation form with type selector
  - Implement condition editor for each rule type
  - Add action configuration (notify, log, webhook)
  - Show rule evaluation history and triggered alerts
  - _Requirements: 5.1, 5.3_

- [ ] 22. Add monitoring and observability
- [ ] 22.1 Implement Prometheus metrics exporters
  - Add metrics endpoint /metrics to each service
  - Export CV pipeline metrics (FPS, detection count, inference latency)
  - Export Fusion Engine metrics (entity count, match rate, processing latency)
  - Export API Gateway metrics (request rate, response time, WebSocket connections)
  - Export RTLS metrics (position update rate, tag count, MQTT connection status)
  - _Requirements: 10.4_

- [ ] 22.2 Set up structured logging
  - Configure Winston or Pino for Node.js services
  - Configure Python logging for CV pipeline
  - Use JSON format for all logs
  - Include correlation IDs for request tracing
  - Add log levels (debug, info, warn, error)
  - Ensure no PII in log messages
  - _Requirements: 9.3, 9.5_

- [ ] 22.3 Create Grafana dashboards
  - Build system overview dashboard with service health
  - Create CV pipeline dashboard with detection metrics
  - Build Fusion Engine dashboard with entity tracking metrics
  - Create API performance dashboard with latency percentiles
  - Add alert dashboard showing active alerts and trends
  - _Requirements: 10.4_

- [ ] 22.4 Write integration tests for monitoring
  - Test metrics endpoint availability
  - Verify metric values are updated correctly
  - Test log output format and content
  - Mock service operations for testing
  - _Requirements: 10.4_

- [ ] 23. Implement privacy and security features
- [ ] 23.1 Add face anonymization for video snapshots
  - Integrate face detection model (MTCNN or RetinaFace)
  - Blur or pixelate detected faces in saved snapshots
  - Make anonymization configurable per camera
  - Store anonymized snapshots in MinIO/S3
  - _Requirements: 9.1, 9.2_

- [ ] 23.2 Implement data retention policies
  - Create background job to delete old entity_positions records
  - Configure retention period per data type (default 90 days)
  - Add retention policy configuration in admin UI
  - Implement soft delete for alerts and configurations
  - _Requirements: 9.4, 7.1_

- [ ] 23.3 Add audit logging
  - Log all configuration changes with user ID and timestamp
  - Log all data access requests (playback, export)
  - Store audit logs in separate PostgreSQL table
  - Create audit log viewer in admin UI
  - _Requirements: 9.5_

- [ ] 23.4 Perform security testing
  - Test JWT validation and expiration handling
  - Test RBAC enforcement for all endpoints
  - Test input validation and SQL injection prevention
  - Test XSS prevention in UI
  - Use OWASP ZAP for automated scanning
  - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

- [ ] 24. Create deployment configurations
- [ ] 24.1 Write production Docker images
  - Create optimized Dockerfile for API Gateway service
  - Create Dockerfile for CV Pipeline with GPU support
  - Create Dockerfile for RTLS Ingest service
  - Create Dockerfile for Fusion Engine service
  - Create Dockerfile for Analytics Service
  - Create Dockerfile for frontend with Nginx
  - Use multi-stage builds to minimize image size
  - _Requirements: 10.1, 10.2, 10.5_

- [ ] 24.2 Create Kubernetes manifests
  - Write Deployment manifests for each service
  - Create Service manifests for internal communication
  - Write Ingress manifest for external access
  - Create ConfigMap for environment variables
  - Create Secret for sensitive credentials
  - Write PersistentVolumeClaim for data storage
  - Add resource limits and requests for each pod
  - _Requirements: 10.1, 10.2, 10.5_

- [ ] 24.3 Set up horizontal pod autoscaling
  - Configure HPA for API Gateway based on CPU and request rate
  - Configure HPA for Fusion Engine based on Kafka lag
  - Set minimum and maximum replica counts
  - Test scaling behavior under load
  - _Requirements: 10.1, 10.2_

- [ ] 24.4 Create database backup and restore procedures
  - Write backup script for PostgreSQL using pg_dump
  - Write backup script for TimescaleDB with continuous aggregates
  - Configure automated daily backups to S3
  - Document restore procedure with step-by-step instructions
  - Test backup and restore process
  - _Requirements: 10.5_

- [ ] 24.5 Write deployment documentation
  - Document prerequisites (Kubernetes cluster, storage, etc.)
  - Create step-by-step deployment guide
  - Document configuration options and environment variables
  - Create troubleshooting guide for common issues
  - _Requirements: 10.1, 10.2, 10.5_

- [ ] 25. Perform end-to-end integration and testing
- [ ] 25.1 Set up test environment with sample data
  - Deploy all services in Docker Compose
  - Load sample floor plans and room configurations
  - Register test cameras with recorded video streams
  - Configure test BlueIOT tags with simulated positions
  - Create test users with different roles
  - _Requirements: 1.1, 2.1, 3.1_

- [ ] 25.2 Execute end-to-end test scenarios
  - Test person enters room (CV detection only) scenario
  - Test tagged person moves through multiple rooms scenario
  - Test multiple people in same room (CV + UWB) scenario
  - Test alert triggered by occupancy threshold scenario
  - Test historical playback of movement scenario
  - Test camera failure and recovery scenario
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 3.1, 4.1, 5.2, 7.2, 7.3_

- [ ] 25.3 Perform load testing
  - Simulate 100 concurrent cameras at 15 FPS
  - Simulate 1000 concurrent UWB tags at 10 Hz
  - Simulate 100 concurrent WebSocket clients
  - Generate 1000 API requests per second
  - Measure and verify latency targets (p95 < 200ms for CV, < 100ms for fusion)
  - Identify and document performance bottlenecks
  - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_

- [ ] 25.4 Validate system requirements
  - Verify detection accuracy meets 85% minimum
  - Verify UWB position accuracy within 30cm
  - Verify fusion matching within 1m spatial and 300ms temporal thresholds
  - Verify alert generation within 2 seconds of threshold breach
  - Verify 99.5% uptime during 24-hour test period
  - _Requirements: 2.1, 3.3, 4.1, 5.2, 10.5_
