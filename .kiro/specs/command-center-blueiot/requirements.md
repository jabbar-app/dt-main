# Requirements Document

## Introduction

The Command Center with BlueIOT system is an intelligent indoor monitoring and digital twin dashboard that tracks human movement and activities in real time across multiple rooms and floors. The system combines BlueIOT's UWB (Ultra-Wideband) positioning system with computer vision distance estimation to provide spatial awareness, safety monitoring, and operational efficiency insights without requiring expensive LiDAR sensors.

## Glossary

- **System**: The Command Center with BlueIOT platform
- **RTLS**: Real-Time Location System using UWB technology
- **UWB**: Ultra-Wideband radio technology for precise indoor positioning
- **CV Pipeline**: Computer Vision processing pipeline for person detection and tracking
- **Fusion Engine**: Component that correlates CV detections with BlueIOT positional data
- **Digital Twin**: 3D virtual representation of physical spaces with real-time occupant tracking
- **Operator**: User who monitors the dashboard and responds to alerts
- **Tag**: BlueIOT UWB device carried by tracked individuals
- **Anchor**: Fixed BlueIOT UWB reference point for positioning
- **Detection**: CV-identified person or object in camera frame
- **Entity**: Unified representation of a tracked person (from CV, UWB, or both)

## Requirements

### Requirement 1

**User Story:** As an operator, I want to view real-time positions of all people in the facility on a 3D digital twin dashboard, so that I can monitor occupancy and movement patterns across multiple floors and rooms.

#### Acceptance Criteria

1. WHEN the System receives position data from BlueIOT tags, THE System SHALL update the digital twin visualization within 100 milliseconds
2. WHEN the System receives person detections from the CV Pipeline, THE System SHALL display detected persons on the digital twin within 200 milliseconds
3. THE System SHALL render a 3D floor plan for each configured floor with room boundaries and camera positions
4. WHEN a person moves between rooms, THE System SHALL update their position continuously at a refresh rate between 10 Hz and 30 Hz
5. THE System SHALL display movement trails for each tracked entity showing the last 30 seconds of movement history

### Requirement 2

**User Story:** As an operator, I want the system to detect and count people using computer vision, so that I can track occupancy even for individuals not carrying BlueIOT tags.

#### Acceptance Criteria

1. WHEN a camera captures video frames, THE CV Pipeline SHALL detect all visible persons with a minimum accuracy of 85 percent
2. THE CV Pipeline SHALL estimate the distance from camera to each detected person with a maximum error of 1 meter
3. THE CV Pipeline SHALL classify the gender of detected persons for demographic analytics
4. WHEN multiple people appear in a camera frame, THE CV Pipeline SHALL track each person individually across consecutive frames
5. THE System SHALL process camera feeds at a minimum rate of 15 frames per second per camera

### Requirement 3

**User Story:** As an operator, I want the system to integrate BlueIOT UWB positioning data, so that I can track tagged individuals with centimeter-level accuracy.

#### Acceptance Criteria

1. THE System SHALL ingest position updates from BlueIOT RTLS via MQTT protocol
2. WHEN a BlueIOT tag transmits position data, THE System SHALL receive and process the update within 50 milliseconds
3. THE System SHALL maintain position accuracy within 30 centimeters for tagged individuals
4. THE System SHALL associate each tag ID with a user profile or object identifier
5. WHEN a tag signal is lost, THE System SHALL mark the entity as inactive after 5 seconds without updates

### Requirement 4

**User Story:** As an operator, I want the system to correlate computer vision detections with BlueIOT tag positions, so that I can have a unified view of all tracked individuals regardless of data source.

#### Acceptance Criteria

1. WHEN the Fusion Engine receives both CV detection and UWB position for the same person, THE System SHALL associate them into a single entity if they are within 1 meter spatially and 300 milliseconds temporally
2. WHEN a CV detection has no matching UWB tag, THE System SHALL create a CV-only entity with estimated coordinates
3. WHEN a UWB tag has no matching CV detection, THE System SHALL display the tag position with a generic avatar
4. THE Fusion Engine SHALL maintain identity consistency for each entity across multiple camera views
5. THE System SHALL cache fused entity data in Redis with a time-to-live of 60 seconds

### Requirement 5

**User Story:** As a security manager, I want to configure alert rules for room occupancy and unauthorized presence, so that I can respond quickly to safety or security concerns.

#### Acceptance Criteria

1. THE System SHALL allow configuration of maximum occupancy thresholds per room
2. WHEN room occupancy exceeds the configured threshold, THE System SHALL generate an alert within 2 seconds
3. THE System SHALL allow configuration of restricted zones with time-based access rules
4. WHEN an entity enters a restricted zone during prohibited hours, THE System SHALL generate an alert immediately
5. THE System SHALL deliver alerts to operators via WebSocket push notifications with visual and audio indicators

### Requirement 6

**User Story:** As an operator, I want to view occupancy metrics and demographic analytics, so that I can understand facility usage patterns and optimize space allocation.

#### Acceptance Criteria

1. THE System SHALL display current occupancy count per room and per floor
2. THE System SHALL provide gender distribution statistics for detected persons
3. THE System SHALL calculate and display average dwell time per room with 1-minute granularity
4. THE System SHALL generate density heatmaps showing high-traffic areas over configurable time windows
5. THE System SHALL persist occupancy metrics to TimescaleDB for historical analysis

### Requirement 7

**User Story:** As an operator, I want to review historical movement data and playback past events, so that I can investigate incidents or analyze traffic patterns.

#### Acceptance Criteria

1. THE System SHALL store all position updates and detections in TimescaleDB for a minimum of 90 days
2. THE System SHALL provide a playback interface with timeline controls for reviewing historical data
3. WHEN an operator selects a time range, THE System SHALL replay entity movements at configurable speeds between 1x and 16x
4. THE System SHALL allow filtering playback by room, floor, or specific entity identifiers
5. THE System SHALL export historical data to CSV format for external analysis

### Requirement 8

**User Story:** As an administrator, I want to configure cameras, rooms, and BlueIOT anchors, so that the system accurately represents the physical facility layout.

#### Acceptance Criteria

1. THE System SHALL provide a configuration interface for defining floor plans with room boundaries
2. THE System SHALL allow registration of cameras with RTSP stream URLs and calibration parameters
3. THE System SHALL allow registration of BlueIOT anchors with physical coordinates
4. WHEN camera calibration parameters are updated, THE System SHALL recalculate distance estimations for subsequent detections
5. THE System SHALL validate configuration changes and prevent invalid spatial relationships

### Requirement 9

**User Story:** As an operator, I want the system to maintain privacy compliance, so that individual identities are protected while still providing useful analytics.

#### Acceptance Criteria

1. THE System SHALL NOT perform facial recognition or biometric identification
2. THE System SHALL provide optional face anonymization in stored video snapshots
3. THE System SHALL aggregate demographic data without storing personally identifiable information
4. THE System SHALL allow operators to configure data retention policies per jurisdiction requirements
5. THE System SHALL provide audit logs of all data access and configuration changes

### Requirement 10

**User Story:** As a system administrator, I want the platform to be scalable and reliable, so that it can handle multiple facilities with hundreds of cameras and thousands of tags.

#### Acceptance Criteria

1. THE System SHALL support a minimum of 100 concurrent camera streams per deployment
2. THE System SHALL track a minimum of 1000 concurrent BlueIOT tags per deployment
3. WHEN a service component fails, THE System SHALL continue operating in degraded mode with remaining components
4. THE System SHALL provide health monitoring metrics via Prometheus exporters
5. THE System SHALL achieve 99.5 percent uptime for core tracking and visualization services
