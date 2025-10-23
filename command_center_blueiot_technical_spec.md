# 🧭 Project Overview — Command Center with BlueIOT (Revised)

## **1. Context & Direction**
Following the executive board’s clarification, this updated overview refines the project concept for the **Command Center with BlueIOT** initiative. The focus will remain on **computer vision (CV)** and **BlueIOT real-time location tracking**, **excluding LiDAR hardware integration**. The reference to **Hexagon DC3 LiDAR Vision** is maintained only as conceptual inspiration for spatial awareness and visualization quality.

---

## **2. Project Vision**
To develop an **intelligent indoor monitoring and digital twin dashboard** capable of tracking human movement and activities in real time across multiple rooms and floors — using a combination of **BlueIOT’s UWB positioning system** and **computer vision distance estimation**.

This system aims to improve **spatial awareness**, **safety**, and **operational efficiency** by providing a clear digital representation of the environment and its occupants, without requiring expensive LiDAR sensors.

---

## **3. Primary Goals**
1. **Integrate BlueIOT RTLS** for real-time indoor tracking of people and assets.  
2. **Use computer vision** to count, classify, and estimate the position and distance of occupants in rooms or corridors.  
3. Combine both data sources into a **3D digital twin dashboard** with live movement visualization.  
4. Maintain a **privacy-compliant** approach with optional face anonymization and demographic-only analytics.  
5. Provide operators and management with **actionable insights** — occupancy, movement patterns, density heatmaps, and alerts.

---

## **4. System Scope & Components**
| Layer | Description |
|--------|--------------|
| **BlueIOT Layer** | UWB anchors and tags for centimeter-level indoor positioning.  |
| **Computer Vision Layer** | Detects and classifies humans; estimates distances and relative positions using RGB depth inference. |
| **Fusion Layer** | Correlates CV detections with BlueIOT positional data to produce unified tracking entities. |
| **Visualization Layer** | 3D real-time dashboard showing each floor, room, and person’s movement trail. |
| **Control Layer** | Alert rules (overcrowding, unauthorized presence) and analytics dashboard. |

---

## **5. Computer Vision Functionality**
- **Person Detection**: Identify and track multiple people using YOLOv8 or similar.  
- **Gender Classification**: Estimate gender for demographic analytics.  
- **Distance & Position Estimation**: Calculate object-to-camera distance and approximate location in a 2D or 3D coordinate space.  
- **Room Activity Metrics**: Number of occupants, movement flow, dwell time, and crowd density.  

The output from CV will complement BlueIOT positioning data — especially useful in rooms or floors where not every person carries a tag.

---

## **6. BlueIOT Integration Highlights**
- Retrieve live tag coordinates from **BlueIOT’s RTLS API** or MQTT stream.  
- Each tag ID is mapped to a user or object in the system.  
- The system updates movements in real time at **10–30 Hz refresh rate**.  
- CV detections without BlueIOT tags will still be represented in the 3D view using estimated coordinates.  

---

## **7. Dashboard Features**
- **Real-Time 3D View:** Shows each floor’s layout and people’s positions.  
- **Occupancy Panel:** Counts active persons by gender, tag presence, and activity state.  
- **Distance Visualization:** Approximate spatial layout derived from CV + UWB correlation.  
- **Alert Center:** Triggers if room capacity or distance thresholds are breached.  
- **Historical Playback:** Review previous movements and density analytics per room or time window.

---

## **8. Expected Deliverables**
| Category | Output |
|-----------|---------|
| **Prototype Dashboard** | Web-based 3D interface (React + Three.js) with live tracking. |
| **Computer Vision Engine** | Person and distance estimation pipeline (YOLOv8 + OpenCV). |
| **BlueIOT Integration** | Real-time MQTT-based positioning service. |
| **Fusion Engine** | Data synchronizer merging CV and UWB tracking. |
| **Analytics Reports** | Occupancy rate, gender split, movement heatmap. |

---

## **9. Excluded from Current Scope**
- **LiDAR hardware** and **volumetric mapping** (concept reference only).  
- **Facial recognition** or biometric identification.  
- **External DC3 Orchestrator or PSIM integrations** (possible in future phases).  

---

## **10. Summary**
The refined Command Center project will focus on **achievable, camera-based distance estimation and BlueIOT integration**, producing a **digital twin dashboard** that reflects real-time human activity in indoor environments. Future hardware expansions (e.g., LiDAR or depth cameras) can be added later, but for now, the emphasis remains on building a robust and reliable **computer vision + UWB positioning core system**.

