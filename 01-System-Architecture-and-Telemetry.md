# 01. System Architecture & Optical Telemetry Pipeline

> **Module:** System Architecture & Data Pipeline  
> **Telemetry Source:** Sportian Mediacoach TRACAB® 25fps Optical Mesh  
> **Predictive Engine:** Microsoft Azure Beyond Stats Machine Learning  

---

## 1. Executive Architecture Overview

LALIGA PULSE is engineered as a high-concurrency, ultra-low-latency event processing network capable of processing **150,000 spatial coordinate points per match minute** while synchronizing interactive prompts across millions of concurrent mobile and broadcast devices.

---

### Diagram 1: High-Level System Topology
```mermaid
flowchart TD
    subgraph Stadium["1. Santiago Bernabéu / Primera División Stadiums"]
        Cameras["ChyronHego / TRACAB® Multi-Camera Array (25 fps)"]
        MatchEvents["Official Match Commissioner & VAR Feeds"]
    end

    subgraph Edge["2. Sportian Edge Gateway (On-Premises)"]
        TrackingCore["TRACAB Tracking Core (Coordinates X, Y, Z + Speed)"]
        OpticalFilter["Coordinate Normalization & Zone Indexer"]
    end

    subgraph CloudCore["3. LALIGA PULSE Azure Event Cloud"]
        Kafka["Apache Kafka Event Stream (Partitions per Match)"]
        AzureML["Microsoft Azure Beyond Stats ML Models"]
        RulesEngine["Game State Machine & Tactical Trigger Generator"]
        SyncEngine["Adaptive Latency Sync & NTP Clock Service"]
        Ledger["FinTech $PULSE Loyalty & Settlement Ledger"]
    end

    subgraph FanEndpoints["4. Consumer & Enterprise Touchpoints"]
        App["LALIGA Official App (React Native SDK)"]
        Fantasy["LALIGA Fantasy (XP & Card Boosts)"]
        OTT["LALIGA+ (HLS Timed ID3 Video Overlay)"]
        Broadcaster["Mediapro SDI Keyer (TV Lower-Third)"]
        StadiumScreen["Stadium Jumbotron & BLE Beacons"]
    end

    Cameras --> TrackingCore
    MatchEvents --> TrackingCore
    TrackingCore --> OpticalFilter
    OpticalFilter --> Kafka
    Kafka --> AzureML & RulesEngine
    AzureML --> RulesEngine
    RulesEngine --> SyncEngine
    RulesEngine --> Ledger
    SyncEngine --> App & Fantasy & OTT & Broadcaster & StadiumScreen
```

---

### Diagram 2: Optical Ingestion & Processing Pipeline
```mermaid
flowchart LR
    A["Raw Optical 25fps<br/>(22 Players + Ball)"] --> B["Spatial Zone Mapping<br/>(Zones 1 to 18)"]
    B --> C["Feature Extraction<br/>(Velocity, xG, Pressing %)"]
    C --> D{"Trigger Criteria<br/>Met?"}
    D -- Yes --> E["15s Challenge Prompt<br/>Dispatched to Fans"]
    D -- No --> F["Background Telemetry<br/>& MSI Update"]
    E --> G["Fan Votes Aggregated<br/>via Redis Cluster"]
    G --> H["Optical Verification<br/>in <2.4s"]
    H --> I["Instant Settlement<br/>& Credit Minting"]
```

---

### Diagram 3: End-to-End Latency Budget
```mermaid
flowchart LR
    T0["0ms: Optical Detection<br/>(TRACAB Lens)"] --> T1["+120ms: Edge Ingest<br/>& Normalization"]
    T1 --> T2["+240ms: Azure Kafka<br/>Event Ingestion"]
    T2 --> T3["+380ms: Tactical State Machine<br/>Trigger Decision"]
    T3 --> T4["+520ms: Push Notification<br/>to User Devices"]
    T4 --> T5["+15.0s: Fan Decision<br/>Window Closes"]
    T5 --> T6["+17.4s: Automated Optical<br/>Telemetry Resolution"]
```

---

### Diagram 4: Mediacoach TRACAB Coordinate Data Model
```mermaid
classDiagram
    class OpticalFrame {
        +int matchId
        +long timestampUtc
        +int frameIndex
        +BallCoordinates ball
        +List~PlayerTracking~ players
        +getZoneIndex() int
    }

    class PlayerTracking {
        +int playerId
        +int teamId
        +float posX
        +float posY
        +float posZ
        +float speedKmh
        +float acceleration
        +int heartRateBpm
    }

    class BallCoordinates {
        +float posX
        +float posY
        +float posZ
        +float trajectoryAngle
        +float velocityKmh
    }

    class TacticalStateTrigger {
        +string challengeId
        +string tacticalType
        +float xGThreshold
        +float pressureIndex
        +int durationSeconds
        +List~OptionModel~ options
    }

    OpticalFrame *-- PlayerTracking
    OpticalFrame *-- BallCoordinates
    OpticalFrame --> TacticalStateTrigger : Evaluates
```

---

### Diagram 5: Global Multi-Region Edge Slicing Cloud Architecture
```mermaid
flowchart TD
    subgraph GlobalUsers["Global Multi-Screen Fanbase (200M+)"]
        Europe["Europe & Spain (Low Latency <35ms)"]
        MENA["MENA & UAE (Dubai Edge Node <45ms)"]
        Americas["Americas & LatAm (<70ms)"]
        Asia["Asia-Pacific & Tokyo (<65ms)"]
    end

    subgraph EdgeCDN["Cloudflare / Azure Front Door Edge Network"]
        CDN_EU["EU Edge Worker"]
        CDN_MENA["Dubai Edge Worker"]
        CDN_AMER["Americas Edge Worker"]
        CDN_ASIA["Asia Edge Worker"]
    end

    subgraph CentralHub["Azure Central Hub (West Europe - Madrid/Amsterdam)"]
        KafkaCluster["Kafka 16-Node Cluster"]
        RedisCluster["Redis In-Memory State Cache (Sharded)"]
        CosmosDB["Azure Cosmos DB (Global Multi-Write)"]
    end

    Europe --> CDN_EU
    MENA --> CDN_MENA
    Americas --> CDN_AMER
    Asia --> CDN_ASIA

    CDN_EU & CDN_MENA & CDN_AMER & CDN_ASIA --> RedisCluster
    RedisCluster <--> KafkaCluster
    KafkaCluster --> CosmosDB
```

---
*Next: [02. In-Match Tactix & Execution Loop](02-In-Match-Tactix-and-Execution-Loop)*
