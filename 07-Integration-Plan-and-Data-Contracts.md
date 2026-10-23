# 07. Ecosystem Integration Plan & Data Contracts

> **Module:** Ecosystem Coherence & Technical Feasibility  
> **Touchpoints:** Sportian Core, LALIGA Official App, LALIGA Fantasy, LALIGA+, Mediapro  
> **Protocols:** Apache Kafka, WebSocket RFC 6455, REST JSON Schema, HLS ID3 Timed Metadata  

---

## 1. Coherent Ecosystem Integration

LALIGA PULSE is not a detached standalone application that forces fans to download a separate utility. It is engineered as a **modular micro-frontend SDK** that embeds directly into the flagship **LALIGA Official App** and links bi-directionally with **LALIGA Fantasy**.

---

### Diagram 30: Full LALIGA Ecosystem Entity-Relationship
```mermaid
erDiagram
    LALIGA_USER ||--o{ PENA_MEMBERSHIP : belongs_to
    LALIGA_USER ||--|| PULSE_WALLET : owns
    LALIGA_USER ||--o{ DUEL_VOTE : casts
    LALIGA_USER ||--o{ FANTASY_TEAM : manages

    PENA_MEMBERSHIP }o--|| OFFICIAL_PENA : references
    OFFICIAL_PENA ||--o{ MATCHDAY_CLAN_SCORE : accumulates

    LIVE_MATCH ||--o{ OPTICAL_FRAME : generates
    LIVE_MATCH ||--o{ TACTICAL_CHALLENGE : triggers
    TACTICAL_CHALLENGE ||--o{ DUEL_VOTE : receives
    TACTICAL_CHALLENGE ||--|| SPONSOR_CAMPAIGN : funded_by

    PULSE_WALLET ||--o{ REWARD_TRANSACTION : executes
    REWARD_TRANSACTION }o--|| MARKETPLACE_ITEM : redeems
```

---

### Diagram 31: Modular Component Class Diagram
```mermaid
classDiagram
    class LaligaPulseSDK {
        +init(userToken: String)
        +subscribeMatch(matchId: String)
        +onTacticalPrompt(callback)
        +submitVote(challengeId, optionId)
        +getLiveMomentum(): Observable~MSI~
    }

    class LatencySyncManager {
        +syncWithAudioWatermark()
        +parseHlsId3Tag(timestamp: Long)
        +calculateOffsetMs(): Int
    }

    class PenaClanManager {
        +getPenaRoster(penaId: String)
        +listenClanChat(penaId: String)
        +broadcastChant(text: String)
    }

    class LoyaltyWalletClient {
        +getBalance(): Long
        +getTier(): FanTier
        +redeemPerk(perkId: String): Promise~Receipt~
    }

    LaligaPulseSDK *-- LatencySyncManager
    LaligaPulseSDK *-- PenaClanManager
    LaligaPulseSDK *-- LoyaltyWalletClient
```

---

### Diagram 32: Kafka Topics & Partitioning Strategy
```mermaid
flowchart TD
    subgraph Producers["Event Ingestion Producers"]
        MC["Sportian TRACAB Optical Ingest (25fps)"]
        BS["Azure Beyond Stats ML Engine"]
        OP["Official Stats Perform Ingest"]
    end

    subgraph KafkaBroker["Kafka Enterprise Cluster (Partitioned by MatchId)"]
        T1["Topic: laliga.optical.tracking.raw<br/>(16 Partitions)"]
        T2["Topic: laliga.tactix.prompts.active<br/>(4 Partitions)"]
        T3["Topic: laliga.fan.votes.stream<br/>(32 Partitions)"]
        T4["Topic: laliga.settlement.outcomes<br/>(4 Partitions)"]
    end

    subgraph Consumers["Downstream Processing Services"]
        StateEngine["Game State Machine"]
        RedisSync["Redis In-Memory State Syncer"]
        LedgerService["$PULSE Token Ledger Service"]
        BroadcastPublisher["Mediapro SDI Gateway"]
    end

    MC --> T1
    BS --> T1
    OP --> T1
    T1 --> StateEngine
    StateEngine --> T2
    T2 --> RedisSync
    RedisSync --> T3
    T3 --> StateEngine
    StateEngine --> T4
    T4 --> LedgerService & BroadcastPublisher
```

---
*Next: [08. Success Metrics & Econometric Model](08-Success-Metrics-and-Econometric-Model)*
