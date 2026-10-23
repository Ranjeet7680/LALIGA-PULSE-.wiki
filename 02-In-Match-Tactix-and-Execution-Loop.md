# 02. In-Match Tactix & 15-Second Execution Loop

> **Module:** Opportunity Area 1 — In-Match Participation  
> **Mechanism:** Synchronous Micro-Predictions & Collective Tactical Duels  
> **Settlement Speed:** Sub-3 Seconds via Optical Telemetry Verification  

---

## 1. The Core In-Match Duel Mechanic

Unlike asynchronous fantasy games or traditional betting, LALIGA PULSE creates **cooperative, rapid-fire tactical duels** synchronized with on-pitch live events. When Mediacoach optical cameras detect a tactical inflection point, a **15-second decision window** opens simultaneously across millions of screens worldwide.

---

### Diagram 6: 15-Second Decision State Machine
```mermaid
stateDiagram-v2
    [*] --> IdleMonitoring: Background Optical Tracking (25 fps)
    IdleMonitoring --> TriggerConditionMet: xG Spike / Set-Piece / Counter-Attack
    TriggerConditionMet --> ActivePromptWindow: Push Notification & 15s Countdown Starts
    ActivePromptWindow --> VoteLocked: User Locks Selection (Option A/B/C)
    ActivePromptWindow --> WindowExpired: 15s Timer Reaches 0.0s
    VoteLocked --> OpticalSettlement: Tracking Data Stream Resolved (<3s)
    WindowExpired --> OpticalSettlement: Unvoted Users Transition to Spectator
    OpticalSettlement --> VerifiedSuccess: Outcome Matches User Selection (+250 $PULSE)
    OpticalSettlement --> VerifiedMiss: Outcome Diverges (+25 Participation XP)
    VerifiedSuccess --> PeñaLeaderboardUpdate: Clan Points Pool Instantly Updated
    VerifiedMiss --> PeñaLeaderboardUpdate
    PeñaLeaderboardUpdate --> IdleMonitoring: Next Duel Standby
```

---

### Diagram 7: Synchronous Prompt Lifecycle Sequence
```mermaid
sequenceDiagram
    autonumber
    actor Fan as Global Fan (App / Second Screen)
    participant SDK as PULSE Client SDK
    participant Edge as Sync Engine / Redis
    participant Core as Tactical Rules Engine
    participant MC as Sportian Mediacoach (TRACAB)

    MC->>Core: Ball positioned at 24.2m free-kick (Zone 14)
    Core->>Edge: Generate 15s Free-Kick Prompt Event
    Edge->>SDK: Push Synchronous Prompt Payload
    SDK->>Fan: Display 15s Countdown Timer & 3 Tactical Options
    Fan->>SDK: Selects Option A ("Direct strike top-right")
    SDK->>Edge: Submit Vote Payload (HMAC Signed)
    Edge->>Edge: Increment Global Option A Counter (Redis INCR)
    Edge-->>SDK: Return Live Crowd Split (64% A, 28% B, 8% C)
    Note over MC,Core: Bellingham kicks ball (98.4 km/h trajectory)
    MC->>Core: Optical Frame Confirms: Ball enters top-right net
    Core->>Edge: Publish Settlement Event: Option A is Correct
    Edge->>SDK: Push Settlement Notification (+250 $PULSE)
    SDK->>Fan: Trigger Haptic Glow & Update Wallet Balance
```

---

### Diagram 8: Micro-Tactix Duel Resolution Matrix
```mermaid
flowchart TD
    Inflow["Optical Event Ingested"] --> Detect{"Event Classification"}
    
    Detect --> FreeKick["Direct Set-Piece<br/>(Distance 18m - 30m)"]
    Detect --> Breakaway["Counter-Attack Isolation<br/>(3v2 or 2v1 Transition)"]
    Detect --> HighPress["Defensive Pressure Threshold<br/>(Pressure Index > 75%)"]
    Detect --> VARReview["VAR Official Review<br/>(Overturn vs Uphold)"]

    FreeKick --> Q1["Direct Curl vs Layoff Pass vs Driven Low Strike"]
    Breakaway --> Q2["Far Post Cross vs Cut Inside Shot vs Overlap Pass"]
    HighPress --> Q3["Break Press in <3 Passes vs Defensive Turnover"]
    VARReview --> Q4["Goal Awarded vs Penalty Given vs No Infraction"]

    Q1 & Q2 & Q3 & Q4 --> Clock["15-Second Synchronous Countdown Timer"]
    Clock --> Settle["Optical Settlement via TRACAB Ingest <3s"]
```

---

### Diagram 9: Optical Verification Sub-3s Timeline
```mermaid
flowchart LR
    S0["Play Outcome Occurs<br/>(Ball Crosses Goal/Pass Completed)"] --> S1["+0.4s: TRACAB Frame<br/>Analysis Completed"]
    S1 --> S2["+1.1s: Event Rules Engine<br/>Matches Outcome to Option ID"]
    S2 --> S3["+1.8s: Redis Leaderboard<br/>Batch Aggregation"]
    S3 --> S4["+2.4s: Client Push Notification<br/>& Haptic Celebration Received"]
```

---

### Diagram 10: Crowd Consensus Split Distribution Model
```mermaid
flowchart TD
    Votes["1,842,910 Live Fan Votes Submitted"] --> Engine["PULSE Consensus Aggregator"]
    
    Engine --> OptionA["Option A: Direct Strike<br/>64% of Global Votes (1,179,462 Fans)<br/>Odds Multiplier: +150 pts"]
    Engine --> OptionB["Option B: Disguised Layoff<br/>28% of Global Votes (516,014 Fans)<br/>Odds Multiplier: +220 pts"]
    Engine --> OptionC["Option C: Driven Low Ball<br/>8% of Global Votes (147,434 Fans)<br/>Odds Multiplier: +310 pts"]

    OptionA & OptionB & OptionC --> PunditComparison["Crowd Tactical IQ (CTIQ) Engine"]
    PunditComparison --> TVGraphic["Pushed to Mediapro TV Broadcast Lower-Third in Real-Time"]
```

---
*Next: [03. Structured Community & Global Peñas](03-Structured-Community-and-Penas)*
